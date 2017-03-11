The `MqttConnection` objects does not handle any exceptions (except for state cleaning up). If an exception is thrown in any event handler, the associated "ack" packet will not be sent.  **If any exception is thrown within the event handling, it will rise from the `Loop` method**. In this case you should either handle the exceptions by yourself and/or let them through the `MqttConnection` stack and handle it after the connection is disposed.

```C#
    try
    {
        using (var conn = new MqttConnection(connArgs))
        {
            conn.Connect();
            try
            {
                conn.PublishReceived += HandlePublishReceived;
                // add more event handlers, etc...

                while (conn.Loop()) // <-- EXCEPTIONS COME OUT HERE
                {
                    // ...
                }

                // ...
            }
            finally
            {
                // this `try {} finally {}` is required for
                // event unbinding / avoid memory leakage
                conn.PublishReceived -= HandlePublishReceived;
            }
        }
    }
    catch (/* ... */)
    {
        // Exceptions that means "bad connection state" should be handled in
        // this level, letting the connection halt and dispose.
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
            // Handle exceptions here when it's safe to continue (eg. the
            // application message content couldn't be handled correctly,
            // but it's ok to keep calm and carry on).
            // Exceptions that aren't handled here are also not handled
            // by the library, and will raise from the `Loop` method call.
        }
    }
```

This code is just a sample. The presented nesting is an example of the logic for exception handling, and you should adapt for you actual code.