#LwM2M-HOPCore wiki


##Index
* HOP Core device information
* Software information
* Firmware upgrade

## Brief description

This firmware is part of the OMA LwM2M Kit, the aim is provide a friendly and easy to use real device with a OMA Client. All the connectivity is carried out over GLoWBAL IPv6 (IPv6 header compression protocol) and supports both IPv6 and IPv4 protocol. 

There are two ways to connect this device to the OMA Server:
- Use the smartphone application
- Use BLE dongle to create a router/gateway.

This OMA Client will provide the following objects:
- OMA object Server
- OMA object Device
- OMA object Connectivity Monitoring
- OMA object Firmware update (simulation via "Package URI")
- OMA object Connectivity Statistics
- IPSO Digital Output (example of manage I/O with LED)
- IPSO Temperature
- IPSO Humidity
- IPSO Noise Detection (unstandardised object to read mic readings)

##Upgrading the firmware

Currently firmware upgrade over the air is under development due to the high requirements of memory impossed by the client. So, in order to keep your firmware updated, check resource 'Firmware version' (/3/0/3) in any OMA Server to check if your current version is older rather than the offered in this repository. Instructions about how to use a TI programmer on HOP Devices can be found in the 'Firmware upgrade' section.