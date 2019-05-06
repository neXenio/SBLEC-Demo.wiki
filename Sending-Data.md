To send data, obtain a `PayloadSender` instance by passing an Android `Context` and a company ID as assigned by the [Bluetooth SIG](https://www.bluetooth.com/specifications/assigned-numbers/company-identifiers).

``` java
Sblec sblec = Sblec.getInstance();
PayloadSender sender = sblec.getOrCreatePayloadSender(this, COMPANY_ID);
```

The same instance will be returned when you request a `PayloadSender` for the same company ID again.

> Note: You may use any value you want as company ID. However, avoid using already assigned company IDs and make sure that you use the same ID for sending and receiving data. For development purposes, you may use `Sblec.COMPANY_ID_UNASSIGNED`.

Next, wrap the data that you want to send into a `SenderPayload`. 

``` java
byte[] bytes = "Hello World".getBytes(StandardCharsets.UTF_8);
SenderPayload payload = new SenderPayloadBuilder()
        .setId(123)
        .setData(ByteBuffer.wrap(bytes))
        .setPriority(PayloadPriorities.LOW)
        .build();
```

The **ID** you assign to a payload may be in range `[10, 255]`. It helps you to identify the payload on the receiving device. IDs in range `[0, 9]` are reserved for the SBLEC protocol.

> Note: You can send different payloads with the same ID. However, on the receiver side, payloads with the same ID will be treated as one `ReceiverPayload` if they have been sent using the same `PayloadSender`. Conflicting data will be discarded.

The **data** may be any non-empty `ByteBuffer`.

> Note: If needed, the specified data will be split up into multiple advertising frames. You should attempt to reduce the size to an absolute minimum.

The **priority** may be any value between `PayloadPriorities.MINIMUM` and `PayloadPriorities.MAXIMUM`. If not specified, the priority will be set to `PayloadPriorities.MEDIUM`.

> Note: If there are multiple payloads to be sent, data from payloads with higher priorities will be sent more frequently.

Finally, pass the `SenderPayload` to the `PayloadSender`.

``` java
sender.send(payload).subscribe(
    () -> Log.v(TAG, "Sending completed"),
    throwable -> Log.w(TAG, "Sending failed", throwable)
);
```

The `send(...)` method will return a `Completable`, which you need to subscribe to. The payload will be sent until you dispose the subscription or until an error occurs, in which case a `Throwable` will be emitted.

> Note: The sending will fail if Bluetooth is disabled or the Bluetooth permission has not been granted.
