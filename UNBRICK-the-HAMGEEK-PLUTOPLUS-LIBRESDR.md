<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/996ad897-3553-47a3-be94-7099daebb0aa" />

# Introduction
Hi everyone, I had 2 bricked LibreSDR's for a few months and I've finally managed to unbrick them thanks to jscardin. 
This guide is for people with SDR's that will not boot on an SD card or even DFU. 

# Prerequisites
1. The files you need are contained here: [unbrick.zip](https://github.com/user-attachments/files/25900381/unbrick.zip) 
2. You will need to download Vitis 2024.2. **DO NOT INSTALL VERSIONS LATER THAN 2024.2**, this is due to XSCT being phased out of modern versions.
3. A microSD card you are willing to format and a computer you can plug it into.
4. Rufus (For formatting the SD card with MBR — **IMPORTANT**).
5. dfu-util for Windows: [dfu-util-0.11-binaries.tar.xz](https://sf-west-interserver-2.dl.sourceforge.net/project/dfu-util/dfu-util-0.11-binaries.tar.xz)
6. A serial program (PuTTY, Termius, etc.). I personally like Termius, but to each their own.
7. Latest release of Tezuka firmware for the relevant SDR.

# Steps to Unbricking the SDR
1. Download and extract the recovery files found here: [unbrick.zip](https://github.com/user-attachments/files/25900381/unbrick.zip)
2. Open Rufus. Under BOOT SELECTION pick **NON-BOOTABLE**. **ENSURE PARTITION SCHEME IS MBR**. Choose **FAT32** for the file system, then click START.
3. Next, copy and paste `mtd0_qspi-fsbl-uboot.bin`, `mtd1_qspi-uboot-env.bin` and `mtd3_qspi-linux.bin` onto the root of the formatted SD card.
4. Open `load_uboot_direct.tcl` in Notepad. Change the `set ps7_init_tcl` and `set uboot_elf` directories to the exact location where you have saved your files. For me, it looked like this:
   > `set ps7_init_tcl "C:/Users/Username/Downloads/unbrick/ps7_init.tcl"`
   > `set uboot_elf "C:/Users/Username/Downloads/unbrick/u-boot"`
5. Insert the prepared SD card into the LibreSDR. Connect the SDR to your computer using the **DEBUG** port.
6. Open your serial program and connect to the **second** of the two COM ports that appear for the SDR. Set the baud rate to **115200**. Keep this terminal window open and visible.
7. Open the **XSCT Console** by navigating to your bin folder in the vitis installation and clicking on xsct.bat, for me this was here C:\Xilinx\Vitis\2024.2\bin. Navigate to your extracted folder using `cd C:/Users/Username/Downloads/unbrick` (make sure to use forward slashes), and run the script by typing:
   ```tcl
   source load_uboot_direct.tcl
8. Immediately watch your serial terminal window. As soon as you see U-Boot text start to scroll, press any key rapidly to interrupt the autoboot process. You should end up at a prompt that looks like Zynq> or LIBRESDR>.

First, initialize the QSPI flash memory and wake up the SD card to ensure it can be read properly. Enter these commands one by one:
```
sf probe
mmc dev 0
mmc rescan
mmc info
```

(If mmc info prints out the capacity and details of your SD card, you are good to proceed. If it doesn't, physically remove and reinsert the SD card, then run `mmc rescan` again).

Flash MTD0 (Bootloader & FSBL): Load the file into RAM and write it to the flash. Wait for it to say Written: OK before moving to the next block.

```
fatload mmc 0:1 0x2000000 mtd0_qspi-fsbl-uboot.bin
sf erase 0x0 +$filesize
sf write 0x2000000 0x0 $filesize
```

Flash MTD1 (U-Boot Environment):

```
fatload mmc 0:1 0x2000000 mtd1_qspi-uboot-env.bin
sf erase 0x100000 +$filesize
sf write 0x2000000 0x100000 $filesize
```

Flash MTD3 (Linux Kernel & Payload): This file is much larger (~31MB), so these commands will take noticeably longer to complete. Let them run.

```
fatload mmc 0:1 0x2000000 mtd3_qspi-linux.bin
sf erase 0x140000 +$filesize
sf write 0x2000000 0x140000 $filesize
```

Once you see the final Written: OK, the internal flash is completely rebuilt. Do not use the reset command. Instead, perform a hard cold boot by completely unplugging the USB cable from the SDR. Wait 5 seconds for the power to drain. Now you can place the sdimg files onto a formatted sd card, put them into your SDR and it should function.
