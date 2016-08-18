Sending and receiving QoS 2 "Exactly Once" messages. In this level you will need persistence if you want to rely on the protocol guarantees.

As mentioned previously, this library provides `InMemoryPersistence` class and `SQLitePersistence` class. You can also implement `IMqttPersistence` interface to suit it to your needs.

Please read [Sending and Receiving QoS 1 Messages](https://github.com/ericvoid/StriderMqtt/wiki/Sending-and-Receiving-QoS-1-messages) before continuing.

Sending Publishes
-----------------

* `conn.Loop()` call is required;
* when constructing a new `PublishPacket`, set `QosLevel` to `MqttQos.AtMostOnce';
* when the `PubRec` response is received `PubRel` is automatically sent;
* `PubrecReceived` event is available for more fine grained control;
* when the `PubComp` response is received, `PubcompReceived` and `PublishSent` events are fired;
* do not call `conn.Send` when `conn.IsPublishing == true` (to avoid loss of order);
* add an event handler to `conn.PublishSent` to be notified when the `PubAck` packet arrives.

Subscribing and Receiving
-------------------------

* `conn.Loop()` call is required;
* when a `Publish` packet is received the `MqttConnection` class will automatically send the corresponding `PubRec` packet;
* when a `Publish` packet is received, the `PublishReceived` event will be triggered only if it wasn't previously received;
* when a `PubRel` packet is received the corresponding `PubComp` packet will be sent automatically;
* `PubrelReceived` is available if you need more fine grained control.