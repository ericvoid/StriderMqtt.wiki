This is a continuation of [Sending and Receiving QoS 0 Messages](/ericvoid/StriderMqtt/wiki/Sending-and-Receiving-QoS-0-messages). It is recommended to read that one before continuing.

***

The next quality of service specified by the MQTT protocol is "at least once", or QoS 1. It means that when there is any problem with the underlying connection or device the sender will redeliver the message, possibly resulting in duplication. This guarantees that all messages will be delivered, but duplication will be used to recover from failures.

Persistence is required to send messages in this level. It is not required to persist anything to receive messages in this level, but you can use it to ignore duplicates.

Sending
-------

Let's assume your client loop looks like this:

```C#
    // ...
    using (var conn = new MqttConnection(connArgs))
    {
        while (conn.Loop() && this.CanKeepConnected)
        {
            // do your stuff
            // Publish stuff
        }

        conn.Disconnect();
    }
```

And you encapsulated the `Publish` procedure as follows:

```C#
    void Publish(MqttConnection conn, String topic, MqttQos qos, byte[] payload)
    {
        conn.Publish(new PublishPacket() {
            QosLevel = message.Qos,
            Topic = message.Topic,
            Message = message.Payload
        });
    }
```

To publish QoS 1 messages, you have to take the following in account:

* a packet id is required, and it should only repeat in the case of redelivery;
* only one message can be in-flight, to guarantee that all messages will be delivered;
* the message should be persisted, so you can redeliver it when required.

Then we change the `Publish` method to become like this:

```C#
    protected void Publish(MqttConnection conn, String topic, MqttQos qos, byte[] payload)
    {
        int packetId = 0;

        if (qos != MqttQos.AtMostOnce) // (1)
        {
            // packet id and persistence needed only on qos levels 1 and 2
            packetId = conn.GetNextPacketId(); // (2)
            persistence.RegisterOutgoingMessage(packetId, qos, topic, payload); // (3)
            this.IsPublishing = true; // (4)
        }

        conn.Publish(new PublishPacket() {
            PacketId = packetId,
            QosLevel = qos,
            Topic = topic,
            Message = payload
        });
    }
```

This code first checks if QoS is not level 0 "at most once" (1). In this case we fetch a new packet id provided by the connection (2) (we will talk more about it later) and we save the outgoing tuple to some persistence (3).
Then we set `IsPublshing = true` (4) so we can avoid multiple in-flight messages (and avoid message loss).

In the condition you could also check if `qos == MqttQos.AtLeastOnce`. But, in the case of QoS 2 those three steps (2, 3 and 4) will also be required, so leave the condition as `!= MqttQos.AtMostOnce` so it will always be correct (even if you don't plan to use QoS 2).

Step 3 does the persistence of the outgoing flow. That method must be sure that the tuple was written to the storage before it returns.

The persistence MUST be done before calling `conn.Publish`, so duplicates happens correctly. The other way around opens an opportunity for unnoticed duplicity. (It starts to make sense to incorporate persistence to the connection, even if only an interface).

`IsPublishing` property can be stored in memory only. Actually there is no reason to store it in the persistent media. This property should be reset (to `false`) when a publish is completed (Puback event) or when the connection is reset. Only publish when `IsPublishing == false`.

Lastly, to follow the Mqtt protocol correctly, we must be able to redeliver:

```C#
    // ...
    using (var conn = new MqttConnection(connArgs))
    {
        Redeliver(conn); // <---

        while (conn.Loop() && this.CanKeepConnected)
        {
            // do your stuff
            // Publish stuff
        }

        conn.Disconnect();
    }

    // ...

    protected void Redeliver(MqttConnection conn)
    {
        OutgoingMessage message = persistence.GetPendingOutgoingMessage();

        if (message != null)
        {
            var publish = new PublishPacket() {
                PacketId = message.PacketId,
                QosLevel = message.Qos,
                Topic = message.Topic,
                Message = message.Payload,
                DupFlag = true
            };

            conn.Publish(publish);
            this.IsPublishing = true;
        }
    }
```

(Ok, I think Mqtt connection must incorporate persistence logic)