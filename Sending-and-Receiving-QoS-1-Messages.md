

Subscribing and Receiving
-------------------------

If you read the QoS 0 document, subscribing and receiving will not be a surprise.

```C#
    using (var conn = new MqttConnection(connArgs))
    {
        conn.PublishReceived += HandlePublishReceived;
        conn.Subscribe(new SubscribePacket()
        {
            Topics = new string[] { "my/subscription/topic" },
            QosLevels = new MqttQos[] { MqttQos.AtLeastOnce }  // <-- QoS 1 aka "At Least Once"
        });

        // loop, publish, etc
    }

    // ...

    void HandlePublishReceived(object sender, PublishReceivedEventArgs e)
    {
        Console.WriteLine(e.Packet.Topic);
        Console.WriteLine(e.Packet.Message);
    }
```

But when receiving messages above QoS 0, you may want to be more cautious. Do all you need to do with the received data **before** the event handler execution finishes. If it ends successfully it is assumed that the data was processed correctly and a `PubAck` message is automatically sent to the broker.

Otherwise, if the event handler throws an exception, the `MqttConnection` object will not do anything. And again, **if any exception is thrown within the event handling, it will rise from the `Loop` method**. In this case you should either handle the exceptions by yourself and/or let them through the `MqttConnection` stack and handle it after the connection is disposed.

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