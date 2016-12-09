Inflight flows count is controlled by the sending side. That is, the client when it is sending to the broker, or the broker when it is sending to a client.

Overall logic:

* QoS 0 PUBLISH sent -> publish next (no in-flight flows)
* PUBACK (QoS 1) message received -> publish next (one in-flight message)
* PUBREC (QoS 2) message received:
    * if next message is QoS 2 and the current flow is the only flow in progress:
        * -> publish next (two in-flight msgs)
* PUBCOMP (QoS 2) message received:
    * if there are no more flows in progress:
         * -> publish next (one in-flight msgs)


QoS 2 - Two inflight flows diagram (safest):

    sender          receiver
    PUBLISH:1  --> 
               <--  PUBREC:1
    PUBREL:1   -->
    PUBLISH:2  -->
               <--  PUBCOMP:1
               <--  PUBREC:2
    PUBREL:2   -->
    PUBLISH:3  -->
    and so on  ...

(it seems that on QoS 2 you can have an arbitrary number of inflight flows)