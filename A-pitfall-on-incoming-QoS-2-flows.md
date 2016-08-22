There is one pitfall on quality of service level 2 (aka. Exactly Once) that I haven't seen documented anywhere. It is a persistence atomicity issue that can affect the receiving side. You should be wary of this if the receiving side is unstable and your application is sensible to duplicate messages.

This issue is present on StriderMqtt client, and it also can affect other clients and brokers.

---

## The Issue

The following code snippet is a method called when Publish packet is received with QoS level 2. It is an actual code from StriderMqtt's `MqttConnection` class. 

    void OnQos2PublishReceived(PublishPacket packet)
    {
        if (!Persistence.IsIncomingFlowRegistered(packet.PacketId))
        {
            if (PublishReceived != null)
            {
                PublishReceived(this, new PublishReceivedEventArgs(packet));
            }

            // Register the incoming packetId, so duplicate messages can be filtered.
            // This is done after "ProcessIncomingPublish" because we can't assume the
            // mesage was received in the case that method throws an exception.
            Persistence.RegisterIncomingFlow(packet.PacketId);

            // the ideal would be to run `PubishReceived` and `Persistence.RegisterIncomingFlow`
            // in a single transaction (either both or neither succeeds).
        }

        Send(new PubrecPacket() { PacketId = packet.PacketId });
    }

As the second comment points out, `PublishReceived` event and `Persistence.RegisterIncomingFlow` should run in a single transaction.

(incomplete)

## Solutions