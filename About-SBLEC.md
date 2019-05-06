About SBLEC
=============

The demo app uses the **S**ecure **B**luetooth **L**ow **E**nergy **C**ommunication library for Android projects. It can be used to exchange data between different Bluetooth enabled devices without requiring a connection.

## Demo

![Header Image](https://raw.githubusercontent.com/neXenio/SBLEC-Demo/master/media/demo.gif)

## Why?

Exchanging data between Bluetooth Low Energy devices requires a connection. The device that wants to send data provides a *GATT server* and the device that wants to receive data connects to that *GATT server* and subscribes to *Characteristic* changes. You can read more about this [here](https://developer.android.com/guide/topics/connectivity/bluetooth-le#connect).

But this approach has a major flaw: One *GATT server* may only handle up to 7 connections at a time (as per Bluetooth specification).

If you want to communicate with more than 7 devices simultaneously, your only option is to use [Bluetooth Low Energy Advertising](https://source.android.com/devices/bluetooth/ble_advertising). Basically, this allows you to broadcast [AdvertiseData](https://developer.android.com/reference/android/bluetooth/le/AdvertiseData) with custom [ManufacturerSpecificData](https://developer.android.com/reference/android/bluetooth/le/AdvertiseData.html#getManufacturerSpecificData()). However, the complete `AdvertiseData` may not exceed 31 bytes (as per Bluetooth Core Specification Version 4 Part A 1.4), out of which some bytes are required for mandatory flags.

If you want to broadcast data that exceeds 24 bytes, the SBLEC library is for you.