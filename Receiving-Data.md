To receive data, optain a `PayloadReceiver` instance by passing an Android `Context` and the company ID that will be used for sending the data.

``` java
Sblec sblec = Sblec.getInstance();
PayloadReceiver receiver = sblec.getOrCreatePayloadReceiver(this, COMPANY_ID);
```

The same instance will be returned when you request a `PayloadReceiver` for the same company ID again.

> Note: You may use any value you want as company ID. However, avoid using already assigned company IDs and make sure that you use the same ID for sending and receiving data. For development purposes, you may use `Sblec.COMPANY_ID_UNASSIGNED`.

Now call `receive()` and subscribe to the returned `Flowable<ReceiverPayload>`.

``` java
receiver.receive().subscribe(
    payload -> Log.v(TAG, "Received payload: " + payload),
    throwable -> Log.w(TAG, "Receiving failed", throwable)
);
```

> Note: The receiving will fail if Bluetooth is disabled or the Bluetooth and Location permissions have not been granted.
