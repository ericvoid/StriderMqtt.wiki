Sending and receiving QoS 1 "At Least Once" messages is a little more complicated. In this level and above, you will need persistence, if you want to rely on the protocol guarantees.

The library provides a built-in `InMemoryPersistence` class, but it is useless in most cases. You may use it if your application will never stop and the machine it is running on will never shutdown. Otherwise you will need to persist in disk.

A `SQLitePersistence` is provided in a separate project. You also can implement your own by implementing `IMqttPersistence` interface, to suit to your needs.

Please read "Sending and Receiving QoS 0 Messages" before continuing.

Sending Publishes
-----------------

* `conn.Loop()` call is required;
* when constructing a new `PublishPacket`, set `QosLevel` to `MqttQos.AtMostOnce';
* do not call `conn.Send` when `conn.IsPublishing == true` (to avoid loss of order);
* add an event handler to `conn.PublishSent` to be notified when the `PubAck` packet arrives.

Subscribing and Receiving
-------------------------

If you read the "Sending and Receiving QoS 0 Messages" document, subscribing and receiving QoS 1 messages will not be a surprise.

```C#
    using (var conn = new MqttConnection(connArgs))
    {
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

The `conn.Loop()` call is required, because it attempts to receive packets and fire the appropriate events. This method returns `true` if it is still connected to the broker. You can break the loop and call `conn.Disconnect()` if it is done exchanging data with the broker.

```C#
        while (conn.Loop())
        {
            // publish, etc
            if (this.IsDataExchangeDone)
            {
                conn.Disconnect();
                break;
            }
        }
```

When handling the received data in `HandlePublishReceived` do all you need to do with the data **before** the event handler execution finishes. If it ends successfully it is assumed that the data was processed correctly and a `PubAck` message is automatically sent to the broker.

Otherwise, if the event handler throws an exception, the `MqttConnection` object won't handle it and the `PubAck` will not be sent. And again, **if any exception is thrown within the event handling, it will rise from the `Loop` method**. In this case you should either handle the exceptions by yourself and/or let them through the `MqttConnection` stack and handle it after the connection is disposed.

```C#
    try
    {
        using (var conn = new MqttConnection(connArgs))
        {
            try
            {
                conn.PublishReceived += HandlePublishReceived;
                // add more event handlers, subscribe, etc

                while (conn.Loop()) // <-- Exceptions come out here
                {
                    // publish, etc...
                }

                // disconnect etc...
            }
            finally
            {
                conn.PublishReceived -= HandlePublishReceived;
            }
        }
    }
    catch
    {
        // Exceptions that means "bad connection state" should be handled in
        // this level, letting the connection dispose and halt.
    }

    // ...

    void HandlePublishReceived(object sender, PublishReceivedEventArgs e)
    {
        try
        {
            // ... do your thing with e.Packet.Message ...
        }
        catch (SomeException)
        {
            // handle exceptions here when it's safe to continue (eg. the
            // application message content couldn't be handled correctly,
            // but it's ok to keep calm and carry on).
        }
    }
```