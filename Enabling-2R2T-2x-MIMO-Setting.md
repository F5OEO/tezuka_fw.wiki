# Enabling 2R2T 2x MIMO Setting
To enable the dual transceiver setting (2xMIMO) on the LibreSDR and related SDR's, first navigate to the SDR internal storage folder when connected to your pc. Here you will find a config.txt file. 

<img width="1045" height="102" alt="Screenshot 2025-09-22 091926" src="https://github.com/user-attachments/assets/6d26f6c0-237d-467c-b9de-3f8cc20d39fd" />

<img width="631" height="291" alt="Screenshot 2025-09-22 092020" src="https://github.com/user-attachments/assets/6f8058ef-79d5-40eb-9758-582cbd0781d5" />

<img width="694" height="1031" alt="Screenshot 2025-09-22 092044" src="https://github.com/user-attachments/assets/5d1438ca-e8f4-4077-a185-aa236be5c8b2" />

Highlighted is the "mode", by default this will be set to "1r1t". Changing this to "2r2t" will enable dual transceivers. 
After changing this, ensure you eject the drive just like you would a USB, then power cycle the SDR. 

## Testing 2R2T
An easy way to test if this is working, is to install SDRangel and add a MIMO device, if all is working correctly, RX channels 0 and 1 should both be outputting the received signal. 

<img width="373" height="322" alt="Screenshot 2025-09-22 100145" src="https://github.com/user-attachments/assets/ea39d6cd-4ef9-4486-9e18-e09eaa9721af" />
<img width="375" height="324" alt="Screenshot 2025-09-22 100154" src="https://github.com/user-attachments/assets/ae893514-f546-4879-9262-eab095d3e3be" />
