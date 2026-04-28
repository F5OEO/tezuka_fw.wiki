# PlutoSky

<img width="1440" height="1115" alt="Hd78876ae339845b99f68b054bb80d0f7E" src="https://github.com/user-attachments/assets/d0cb3ec8-2a0f-49cd-ae7f-7f02f6e9d43a" />

Following [this conversation](https://github.com/F5OEO/tezuka_fw/issues/200), the setup of the PlutoSky 7020 board from AliExpress is quite simple.

## Firmware selection

1. Navigate to [release](https://github.com/F5OEO/tezuka_fw/releases)
1. Search for the `tezuka-fishball7020` firmware
1. Insert the MicroSD card to the computer
1. Copy the content of the `sdimg` folder to the root of the card
1. Insert the SD back to the device
1. Plug the USB cable

## Installing the drivers

Before following the next steps, ensure the device drivers are installed as described in the [Analog Devices](https://github.com/analogdevicesinc/plutosdr-m2k-drivers-win/releases) documentation.

## Console

Access to the console is granted using the `Debug` port of the device. Default login is user `root` and password `analog`

## Configuring the network

### Default address

The network is on `192.168.2.1/24` by default when connecting via the `USB` port of the device (assuming you installed the Analog Devices driver as described above).

### Changing the IP

1. Connect the PlutoSky board to the PC using the `USB` port on the device, wait some seconds and a mass storage device should show up.
2. Open the `config.txt` file
3. Scroll down to the `[USB_ETHERNET]` section and configure as needed:

```conf
[USB_ETHERNET]
ipaddr_eth=192.168.100.103
netmask_eth=255.255.255.0
gateway_eth=192.168.100.1
```

4. Eject the USB device from the PC and the settings will be reloaded