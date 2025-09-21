# Enabling 2R2T 2x MIMO Setting
To enable the dual transceiver setting (2xMIMO) on the LibreSDR and related SDR's, first navigate to the SDR internal storage folder when connected to your pc. Here you will find a config.txt file. 

<img width="1045" height="102" alt="Screenshot 2025-09-22 091926" src="https://github.com/user-attachments/assets/6d26f6c0-237d-467c-b9de-3f8cc20d39fd" />

<img width="631" height="291" alt="Screenshot 2025-09-22 092020" src="https://github.com/user-attachments/assets/6f8058ef-79d5-40eb-9758-582cbd0781d5" />

<img width="694" height="1031" alt="Screenshot 2025-09-22 092044" src="https://github.com/user-attachments/assets/5d1438ca-e8f4-4077-a185-aa236be5c8b2" />

Highlighted is the "mode", by default this will be set to "1r1t". Changing this to "2r2t" will enable dual transceivers. 
After changing this, ensure you eject the drive just like you would a USB, then power cycle the SDR. 