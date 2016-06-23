The minimal quality of service provided by MQTT is 0. It is also called "at most once", meaning that the messages are sent once and it is OK to loose them.

First of all let's establish a MQTT connection and publish a "hello world" message:

```C#
    var connArgs = new MqttConnectionArgs()
    {
        ClientId = "my-strider-client",
        Hostname = "some-broker.com",
        Port = 1883
    };

    using (var conn = new MqttConnection(connArgs))
    {
        conn.Publish(new PublishPacket() {
            QosLevel = MqttQos.AtMostOnce,
            Topic = "my/test/topic",
            Message = Encoding.UTF8.GetBytes("Hello world!")
        });

        conn.Disconnect();
    }
```

Use the `MqttConnectionArgs` to set the options like client id, host name and the port. It also support many more arguments like user name, password, will message, keep alive period, protocol version and so on.

In the following line we instantiate a `MqttConnection` with the arguments we set previously. Follow the `using` pattern to ensure its disposal. If the connection is made it enters the block, otherwise the constructor throws an exception. Then we send the "Hello World!" message to 'my/test/topic' topic. Finally it will disconnect and quit the block.

Keeping It Connected
--------------------

Now if we don't want to disconnect right away, we can do this:

```C#
    using (var conn = new MqttConnection(connArgs))
    {
        while (conn.Loop() && this.CanKeepConnected)
        {
            // do your stuff
        }

        conn.Disconnect();
    }
```

The `Loop` method actually tries to receive MQTT packets from the underlying socket connection and sends `Ping` packets when required.

Subscribing and Receiving
-------------------------

To subscribe to topics, bind to the `PublishReceived` event and call the `Subscribe` method inside the `using` block:

```C#
    using (var conn = new MqttConnection(connArgs))
    {
        conn.PublishReceived += HandlePublishReceived;
        conn.Subscribe(new SubscribePacket()
        {
            PacketId = conn.GetNextPacketId(),
            Topics = new string[] { "my/subscription/topic" },
            QosLevels = new MqttQos[] { MqttQos.AtMostOnce }
        });

        while (conn.Loop())
        {
            // etc...
        }

        conn.PublishReceived -= HandlePublishReceived;
    }

    // ...

    void HandlePublishReceived (object sender, PublishReceivedEventArgs e)
    {
        Console.WriteLine(e.Packet.Topic);
        Console.WriteLine(e.Packet.Message);
    }
```

When subscribing it is required to set the packet id. In this case we retrieve it from `conn.GetNextPacketId()`. The `MQTTConnection` keeps track of the last used packet id to conveniently retrieve a new one as needed.

In the `HandlePublishReceived` the received packet's data is in the `Packet` field of the `PublishReceivedEventArgs`. **If any exception is thrown within the event handling, it will rise from the `Loop` method.**

If you need to know whether the subscription succeeded or not, bind to the `SubackReceived` event. The event args provide the granted QoS levels in the `GrantedQosLevels` field.

```C#
    using (var conn = new MqttConnection(connArgs))
    {
        conn.SubackReceived += HandleSubackReceived;
        // ...
    }

    // ...

    void HandleSubackReceived(object sender, SubackReceivedEventArgs e)
    {
        foreach (var qos in e.GrantedQosLevels)
        {
            Console.WriteLine("QoS Level {0} granted", qos);
        }
    }
```

Last but not least, remember to unbind the events:

```C#
    using (var conn = new MqttConnection(connArgs))
    {
        try
        {
            // bind events
            conn.PublishReceived += HandlePublishReceived;
            conn.SubackReceived += HandleSubackReceived;
            
            // subscribe, loop, publish, disconnect, etc...
        }
        finally
        {
            // unbind events
            conn.PublishReceived -= HandlePublishReceived;
            conn.SubackReceived -= HandleSubackReceived;
        }
    }
```
