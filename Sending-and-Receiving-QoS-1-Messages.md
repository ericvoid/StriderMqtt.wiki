Sending and receiving QoS 1 "At Least Once" messages is a little more complicated. In this level and above, you will need persistence, if you want to rely on the protocol guarantees.

The library provides a built-in `InMemoryPersistence` class, but it is useless in most cases. You may use it if your application will never stop and the machine it is running on will never shutdown. Otherwise you will need to persist in disk.

A `SQLitePersistence` is provided in a separate project. You also can implement your own by implementing `IMqttPersistence` interface, to suit to your needs.

Please read [Sending and Receiving QoS 0 Messages](https://github.com/ericvoid/StriderMqtt/wiki/Sending-and-Receiving-QoS-0-messages) before continuing.

Sending Publishes
-----------------

* `conn.Loop()` call is required to send and receive packets;
* when constructing a new `PublishPacket`, set `QosLevel` to `MqttQos.AtMostOnce';
* do not call `conn.Send` when `conn.IsPublishing == true` (to avoid loss of order);
    * if you do that the connection *will not* complain or throw exceptions, but you will be disrupting the protocol;
* add an event handler to `conn.PublishSent` to be notified when the `PubAck` packet arrives.

Subscribing and Receiving
-------------------------

If you read the "Sending and Receiving QoS 0 Messages" document, subscribing and receiving QoS 1 messages will not be a surprise.

```C#
    using (var pers = new SqlitePersistence("mqtt.sqlite3"))
    using (var conn = new MqttConnection(connArgs, pers))
    {
        conn.Connect();
        conn.PublishReceived += HandlePublishReceived;
        conn.Subscribe(new SubscribePacket()
        {
            Topics = new string[] { "my/subscription/topic" },
            QosLevels = new MqttQos[] { MqttQos.AtLeastOnce }  // <-- QoS 1 aka "At Least Once"
        });

        while (conn.Loop())
        {
            // publish, etc
        }
    }

    // ...

    void HandlePublishReceived(object sender, PublishReceivedEventArgs e)
    {
        Console.WriteLine(e.Packet.Topic);
        Console.WriteLine(e.Packet.Message);
    }
```

If you set `connArgs.CleanSession = False` you will need to provide persistence. Provide at least an `InMemoryPersistence` object to ensure the protocol's guarantees in the lifetime of the process, or a more durable persistence, such as `SqlitePersistence`, according to your needs.

The `conn.Loop()` call is required, because it attempts to receive packets and fire the appropriate events. This method returns `true` if it is still connected to the broker. You can break the loop and call `conn.Disconnect()` when it is done exchanging data with the broker.

When handling the received data in `HandlePublishReceived` do all you need to do with the data **before** the event handler execution finishes. If it ends successfully it is assumed that the data was processed correctly and a `PubAck` message is automatically sent to the broker.

Otherwise, if the event handler throws an exception, the `MqttConnection` object won't handle it and the `PubAck` will not be sent. Read [Exception handling](/ericvoid/StriderMqtt/wiki/Exception-Handling) page to know more about this.
