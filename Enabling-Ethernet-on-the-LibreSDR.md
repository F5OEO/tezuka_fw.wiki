# Enabling Ethernet on the LibreSDR
To enable Ethernet on the LibreSDR, first navigate to the config.txt file found on the SDR internal storage. 
Edit the "**_ipaddr_eth_**" under the "**_[USB_ETHERNET]_**" section to a IP of your choice. I used "192.168.1.10". This can be seen in the screenshot below.

<img width="596" height="435" alt="Screenshot 2025-09-22 094725" src="https://github.com/user-attachments/assets/dbd4f13f-6f31-4da0-9bcd-de56ff091938" />

Once edited, eject the drive and power cycle the SDR.
Following this, navigate to the "network & internet" > "Ethernet" page in Windows, depending on your pc, you may have to manually change the IP assignment to match that of the **_ipaddr_eth_** you set earlier.
To do this, click on the unidentified network showing up in the ethernet page, click the edit button next to the IP assignment section. Change it from "**_Automatic (DHCP)_**" to "**_Manual_**". Then enable IPv4 and set the address to "**_192.168.1.20_**". Then change the subnet mask to "**_255.255.255.0_**". Now click save and you should be finished. 

## Testing the connection
To test the connection, open up command prompt and type "ping 192.168.1.10". If packets are being sent and received, then the connection is successful. 

## Using Ethernet mode in SDR++
To use the Ethernet connection in SDR++, open the plutoSDR panel and you should see a (ip) connection. Click on this and you will be using Ethernet. 

<img width="1402" height="714" alt="Screenshot 2025-09-19 132521" src="https://github.com/user-attachments/assets/f69d1f71-7d14-415d-9882-0d6fcd6b6e33" />
