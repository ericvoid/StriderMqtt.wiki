If neither `InMemoryPersistence` or `SqlitePersistence` classes suits your requirements or environment, you can do your own persistence class by implementing `IMqttPersistence` interface.

Persistence is needed if you require the guarantees in QoS levels 1 (at least once) and 2 (exactly once).

In QoS level 0 there are no guarantees, so messages can be lost. In the next level (QoS 1) the protocol guarantees you won't lose messages: duplicate messages are sent to assure the other end received it. In the last level (QoS 2) you will receive every message exactly once, with no message loss or duplicity (duplicates are sent to assure the message was received by the other end, and the receiving side must be capable to detect these dups).

In the quality of service level 1 you only need to implement the `LastOutgoingPacketId` property and the outgoing flow methods. The incoming flow methods aren't used for this level. The MQTT client (and the broker) SHOULDN'T do any efforts to detect duplicity on the received messages. Duplicity check MAY be done on application level.

In the quality of service level 2 you need to implement all the methods.

If your are not going to send messages you don't need to implement outgoing flow methods. And if you won't receive messages you don't need to implement incoming flow methods.

See `InMemoryPersistence` and `SqlitePersistence` for sample implementations.

---

# IMqttPersistence

**Attention:** All the methods MUST flush the data to the persistence synchronously (before they return).

## Session Related

**`void Clear();`**

Clear all persisted data for the current session. This is called when a connection is made with `CleanSession` set, after the connection is established and also after it is closed.

## Outgoing Flows

The following methods keep track of the outgoing flows, and used for retrials upon reconnection.

**`ushort LastOutgoingPacketId { get; set; }`**

This property should only store the `ushort` value on set and retrieve it on get. It is used to set the packet id on the outgoing flow packets.

Used for all qualities of service.

**`void RegisterOutgoingFlow(OutgoingFlow outgoingMessage);`**

This method should store the tuple defined by `OutgoingFlow` on persistence. The `OutgoingFlow` class defined in `Persistence.cs` file is used to define the state of an outgoing flow:

* PacketId: the packet id used for the flow;
* Topic: the topic the message is being published to;
* Qos: the quality of service of the flow;
* Payload: the data being sent to the other end;
* Received: a flag that is set to `true` when a `PubRec` packet is received (QoS 2 only).

Used for QoS 1 and 2.

**`IEnumerable<OutgoingFlow> GetPendingOutgoingFlows();`**

Should retrieve the `OutgoingFlow` objects that are still pending to complete. The objects should be in the same order as they were registered by `RegisterOutgoingFlow`.

Used for QoS 1 and 2.

**`void SetOutgoingFlowReceived(ushort packetId);`**

Should set the flag `Received` in the corresponding `OutgoingFlow` object (matching by the given packet id). Used for QoS 2 only, when the `PubRec` reply packet is received.

**`void SetOutgoingFlowCompleted(ushort packetId);`**

Should delete an `OutgoingFlow` object matched by the given packet id (or mark it as completed). Used in QoS 1 when a `PubAck` packet is received, and on QoS 2 when a `PubComp` is received.


## Incoming Flows

The following methods are used for Quality of Service level 2 (Exactly Once). They keep track of the incoming packet ids, and to check if duplicates were received or not.

**`void RegisterIncomingFlow(ushort packetId);`**

Should persist the given packet id in an "incoming packet ids" set. The data structure should behave like a set, it mustn't contain multiple entries of the same value.

This method is called when a `Publish` packet is received with QoS 2.

**`void ReleaseIncomingFlow(ushort packetId);`**

Should remove the given packet id from the "incoming packet ids" set. If many entries of that packet id is found, remove them all.

This method is called when a `PubRel` packet is received. Used only for QoS 2.

**`bool IsIncomingFlowRegistered(ushort packetId);`**

Should return `true` when the given packet id is present in the "incoming packet ids" set, otherwise `false`. Only for QoS 2.