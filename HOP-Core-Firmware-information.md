#HOP Core device information

## Intro

The main goal of our HOP Bluetooth Smart Devices is provide an already programmed device in order to prevent users the need of develop embedded systems, something which sometimes presents several difficulties due to the common constraints such as memory, computing capacity, ...

In addition, our devices goes far away than common devices, providing the same standard profiles (to be 100% compatibles) but including extra features. Our devices also provides new Profiles (some of they in process of standarization) and also extra capabilities such as IPv6 over Bluetooth Low Energy 4.0.
 
## The device

The core of HOP Bluetooth Smart Devices is based in a little single-device which contains the controller, the communication stack, the host, the profiles, the application, … All inside of the Texas Instruments CC2540/CC2541 chip. It is most cost effective and provides the lowest-power performance.

CC2540 and CC2541 appear to be similar, but they have different features:
- CC2540 support USB interface and can achieve a higher power transmission than CC2541.
- CC2541 support I2C interface and have a lower power consumption than CC2540.

Due to their differentiated properties, CC2540 chip is used currently in USB Dongles, to create routers or gateways, and CC2541 chip is used on peripheral Devices.

This core can be extended with several kind of sensors via I2C interface. This increases the number of possible use cases to almost infinite. It’s also possible, at the cost of lost the low-power consumption state, integrate legacy technologies by using RS 232 serial interface. This means the device lifetime is reduced in a considerably way, but is a open possibility if the device is feed using other ways rather than batteries.

![HOP Core](http://storage.googleapis.com/oma/HOP_Core.png)

Currently this device is distributed by HOP Ubiquitous S.L. and inside of the OMA LwM2M Kit.
