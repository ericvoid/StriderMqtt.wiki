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
        conn.Connect();

        conn.Publish("my/test/topic",
            Encoding.UTF8.GetBytes("Hello world!"),
            QosLevel = MqttQos.AtMostOnce);

        conn.Disconnect();
    }
```

Use the `MqttConnectionArgs` to set the options like client id, host name and the port. It also support many more arguments like user name, password, will message, keep alive period, protocol version and so on.

In the following line we instantiate a `MqttConnection` with the arguments we set previously. Follow the `using` pattern to ensure its disposal. The first thing to do in the block is to call the `Connect` method. Then we send the "Hello World!" message to 'my/test/topic' topic by calling the `Publish` method. And lastly `Disconnect` is called before quitting the block.

Do not reuse `MqttConnection` objects. It is meant to be disposed once the connection closes.

Keeping It Connected
--------------------

Now if we don't want to disconnect right away, we can do this:

```C#
    using (var conn = new MqttConnection(connArgs))
    {
        conn.Connect();

        while (conn.Loop() && this.CanKeepConnected)
        {
            // do your stuff
        }

        conn.Disconnect();
    }
```

The `Loop` method actually tries to receive MQTT packets from the broker, sends `Ping` packets when required, and triggers events. You can break the loop and call `conn.Disconnect()` when it is done exchanging data with the broker.

```C#
        while (conn.Loop())
        {
            // publish, etc...

            if (this.IsDataExchangeDone)
            {
                break;
            }
        }

        conn.Disconnect();
```

Subscribing and Receiving
-------------------------

To subscribe to topics and receive messages from the MQTT broker, bind to the `PublishReceived` event and call the `Subscribe` method inside the `using` block:

```C#
    using (var conn = new MqttConnection(connArgs))
    {
        conn.Connect();

        conn.PublishReceived += HandlePublishReceived;
        conn.Subscribe(new string[] { "my/subscription/topic" },
            new MqttQos[] { MqttQos.AtMostOnce });

        while (conn.Loop())
        {
            // etc...
        }
    }

    // ...

    void HandlePublishReceived(object sender, PublishReceivedEventArgs e)
    {
        Console.WriteLine(e.Packet.Topic);
        Console.WriteLine(e.Packet.Message);
    }
```

The `conn.Looop()` call is required because it attempts to receive packets from the broker. If it receives messages from the subscribed topics, it triggers the `PublishReceived` event.

In the `HandlePublishReceived` event handler the received packet's data is found in the `Packet` field of the `PublishReceivedEventArgs`. **If any exception is thrown within the event handling, it will rise from the `Loop` method.**

If you need to know whether the subscription succeeded or not, bind to the `SubackReceived` event. The event args provide the granted QoS levels in the `GrantedQosLevels` field.

```C#
    using (var conn = new MqttConnection(connArgs))
    {
        conn.Connect();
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
        conn.Connect();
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
