**TLDR**: you may receive duplicate messages without the DUP flag set, so if your application is sensitive to duplicate data you need to verify for duplicity on the application level without relying on the DUP flag.

## Summary

There is one pitfall on the protocol's quality of service level 2 (aka. Exactly Once) that I didn't see documented anywhere. It is a persistence atomicity issue that can affect the receiving side. You should be wary of this if the receiving side is unstable (such as telemetry devices and smartphones) and your application is sensible to duplicate messages.

This issue is present on StriderMqtt client, and it also can affect other clients and brokers.

## The Issue

The following code snippet is a method called when Publish packet is received with QoS level 2. It is an actual code from StriderMqtt's `MqttConnection` class. 

```C#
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
```

This method checks if the message was already received by calling `Persistence.IsIncomingFlowRegistered`. If the message wasn't received, it triggers the `PublishReceived` event (handing the publish packet to the application layer) and then registers the incoming flow calling `Persistence.RegisterIncomingFlow`. At last, it sends a `PubRec` response packet.

If the process dies during the second step (`Persistence.RegisterIncomingFlow` call) and it is unable to completely write the entry on the storage (SSD, HD, etc), your application will be in a bad state. In other words, the application received and processed the message, but the client was unable to register that the message was received. When the client reconnects, the broker will retry to send the message, and the client will handle it as the message wasn't received previously.

Someone could say "then swap those lines of code, first register the incoming flow and then trigger the event". This would be worse in unstable environments, because if the process dies during the event handling there will already be an entry for the incoming flow. So when the broker retries to send the message it will be ignored and the associated data will be lost.

Others could say to process the payload on the PUBREL/PUBCOMP stage. But the exact same issue would happen:

1. PUBREL received;
2. Handle the payload;
3. Release the related packet id;
4. send PUBCOMP

If the payload is successfully handled, but the receiver fails to release the packet id (and PUBCOMP is not sent), when the sender retries to PUBREL in the future a duplicate entry will be yield.

## Solutions

The best would be to run both `PublishReceived` and `RegisterIncomingFlow` within a single transaction. But I preferred to not bring this responsibility to StriderMqtt, because we can't assume or impose that both application data and MQTT client's persistence data are stored in the same database, or in the same file, or even in the same storage unit. Besides, MQTT 3.1.1 specification makes no mention of requiring a transaction-capable database in both ends to support QoS 2.

One solution is to make a duplicity check on the application layer. When storing the data, also store the associated packet id so it can be verified for duplicity. Remember that if more than one write is done in this case you should do it in one transaction.

Another solution on the application layer is to make the receive operation "idem potent". In other words, if you receive same message repeatedly the final state will be the same. But again, **your application** should be able to do that.

## (addendum)

When sending a `Publish` packet in QoS 1 or 2, there also can be a similar problem on the application level. Consider the following snippet:

    conn.Publish(myObject.ToPublish());
    this.MarkAsPublished(myObject);

`MarkAsPublished` can execute the code that marks the message as already sent (so it can flag packets appropriately in the occasion of retrial), or to remove the packet from an outgoing queue, or etc.

If the process dies during `MarkAsPublished`, there will also be a state issue (the data went through the network, but it was registered as not published).

Write more on this later (and change title to "MQTT pitfalls").