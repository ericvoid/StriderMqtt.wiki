Inflight flows count is controlled by the sending side. That is, the client when it is sending to the broker, or the broker when it is sending to a client. The in-flight flows count is closely tied to the quality of service guarantees.

To refresh our memories, the qualities of service are as follows:

* QoS 0 - At most once: the sender part will send the message at most once, and if the broker doesn't receive it, the message is lost forever (and it shouldn't be a problem - a new message replacing it will be sent soon);
* QoS 1 - At least once: the sender part will send the message at least once, a duplicate message will be sent in the case of connection loss:
  * eg: `A B C [connection lost] C D E ...` (C was sent twice);
  * although the sender part will send a duplicate message with DUP flag on, the receiving part should not discard it;
* QoS 2 - Exactly once: the receiving part should receive the message only once:
  * in the case of connection loss during the first round trip (publish - pubrec), the sender part will send a duplicate publish and the receiving part shouldn't produce a duplicate;
  * in the case of connection loss during the second round trip (pubrel - pubcomp), the sender part will send the pubrel again and the receiving part shouldn't produce a duplicate.

In QoS 0 there is no concern about in-flight messages because there are no replies and no guarantees.

In QoS 1 the limit of in-flight messages is one. If more than one in-flight message is sent, you can end up shuffling the messages. Eg. `A B C D [connection lost] C D E...` both C and D messages can be received repeatedly and it MUST NOT happen.

In QoS 2 the limit of in-flight messages is 65534. But if the receiving part is not very reliable, in the terms of the protocol guarantees, it is safer to use 2 simultaneous in-flight flows - **carefully**.

It is probable that if two flows are NOT doing the same round trip stage there will be no problems. In other words, only one flow is in the publish-pubrec stage at the same time, and only one flow is in the pubrel-pubcomp stage at the same time. But if you want it to be the safest and keep it simple, go for 1 in-flight message (sacrificing the throughput).

Overall safe logic (on the sender perspective):

    On QoS 0 PUBLISH sent:
        Start next flow (no in-flight messages)

    On PUBACK (QoS 1) packet received:
        Start next flow (1 in-flight message)

    On PUBREC (QoS 2) packet received:
        if next flow is QoS 2 and the current flow is the only flow in progress:
            Send PUBREL
            Start next (two in-flight messages)

    On PUBCOMP (QoS 2) packet received:
        if there are no more flows in progress:
            Start next (one in-flight msgs)
        if there is only one flow in progress
                and it is QoS 2
                and the corresponding PUBREL was sent
                and the next flow is QoS 2:
            Start next (two in-flight messages)
            # for the case when the receiving part does not reply in order


Two QoS 2 inflight flows diagram:

    sender          receiver
    PUBLISH:1  --> 
               <--  PUBREC:1
    PUBREL:1   -->
    PUBLISH:2  -->
               <--  PUBCOMP:1
               <--  PUBREC:2
    PUBREL:2   -->            (send the pubrel before the publish)
    PUBLISH:3  -->
    and so on  ...

QoS 2 reply shuffle example:

    sender          receiver
    PUBLISH:1  --> 
               <--  PUBREC:1
    PUBREL:1   -->
    PUBLISH:2  -->
               <--  PUBREC:2  (publish reply sent before the pubrel reply)
               <--  PUBCOMP:1
    PUBREL:2   -->
    PUBLISH:3  -->
               ...

This way the receiving part will not lose the messages ordering, unless the receiving part implementation is very bad.

When resuming flows during re-connection, always send the PUBREL packet before the PUBLISH packet.


## Arbitrary In-flight Messages On QoS 2

If the sending part and the receiving part are implemented accordingly, the limit of in-flight messages is QoS 2 level is 65534.

In this level, the meaning of the exchanged packets are:

* PUBLISH - the message contained in the payload should be forwarded to the clients subscribed to the given topic, and if this packet was already received just ignore it (pubrec reply expected anyways);
* PUBREC - the PUBLISH packet was received and the message was (or will be) processed accordingly;
* PUBREL - release the packet id so the when another PUBLISH packet containing this id is received it is considered new (not duplicate); in the case the packet id is already released just ignore it (pubcomp reply expected anyways);
* PUBCOMP - the packet id was released and the current flow is completed.

The following must be true to support (mostly) unbounded quantity of in-flight messages:

* the sending part always send publishes and pubrels in the correct order (considering that there will be connection loss);
* on re-connection resuming publishes are always sent before the new publishes;
* on re-connection resuming pubrels are always sent before the reply pubrels;
* the receiving part processes the messages respecting the order that they were received (ignoring duplicate publishes and pubrels);

For example, if sender sends the following publishes:

    p1, p2, p3, p4 [connection loss] p2, p3, p4, p5 [x] p4, p5, p6 ...

The receiving part MUST process it as `p1, p2, p3, p4, p5, p6 ...`. And the same accounts for pubrels.

And finally the main drawback of multiple in-flight messages are waste of network usage (if this is a concern) and persistence storage limits (in the case of clients mainly).