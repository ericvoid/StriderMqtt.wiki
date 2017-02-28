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

In QoS 2 there is no limit for inflight messages. But in reality most clients and brokers only implement up to QoS 1, and there are some software that has poor implementation of the last level. So it actually depends on the implementation of both receiving and sending sides. The limits can be:

* 65534: only bounded by the maximum value of packet ids (both sending and receiving parts should have the **correct implementation of protocol**, and the client must have enough storage and network resources to send and/or receive so many "simultaneous" messages);
* Two: a safer alternative when the receiving side is not very reliable, but a quite complex to implement;
* One: if you want it to be the safest and keep it simple, go for 1 in-flight message - sacrificing the messages throughput.

If you really need QoS 2, test the interaction of your clients/broker setup. Roll your sleeves. If your broker breaks the protocol's guarantees when sending/receiving unbounded in-flight messages and you really need more than one in-flight message, then try the following guide.

## Safe Two-In-flight Messages On QoS 2

It is probable that if two flows are NOT doing the same round trip stage there will be no problems. In other words, if only a single flow is in the `publish-pubrec` stage and only another one is in the `pubrel-pubcomp` stage at the same time, there will be no duplication or shuffling.

Overall safe logic (on the sender perspective):

    On QoS 0 PUBLISH sent:
        Start next flow (no in-flight messages)

    On PUBACK (QoS 1) packet received:
        Start next flow (1 in-flight message)

    On PUBREC (QoS 2) packet received:
        if next flow is QoS 2 and the current flow is the only flow in progress:
            Send Pubrel
            Start next (two in-flight messages)
        if there is another flow in pubrel-pubcomp stage:
            Do NOT send Pubrel
            Do NOT start next flow

    On PUBCOMP (QoS 2) packet received:
        if there are no more flows in progress:
            Start next (one in-flight msgs)
        if there is only one more flow in progress and it is QoS 2:
            if the corresponding Pubrel was NOT sent:
                Send that flow's Pubrel
            if the next flow is QoS 2:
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
