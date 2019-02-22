# Kali-Gem Installation Guide  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/2018.11-Kali-Gem_medium.jpg)
  
* The Gemini PDA is a multi-boot Android smartphone with a keyboard that supports the installation of up to three operating systems side-by-side (currently any three of the following: Android, Sailfish, Debian, Kali Linux).  
* Operating systems aren't installed but flashed using the Smart Phone Flash tool provided by Mediatek.
* To flash a new Gemini PDA with rooted Android and Kali Linux requires only 4 steps:  
1. Download and extract the Kali-Gem firmware archive, which includes everything to setup the Gemini with the following partition table:
   
    1. Android (rooted) 16 GB  
    2. Kali Linux 40 GB  
    3. Empty  
    
2. Download, install, and run the SP Flash tool  
3. Backup the current NVRAM partition  
4. Flash the Kali-Gem firmware  
  

### 1. Download and extract the Kali-Gem firmware folder available here:  
tbd  
The folder contains all files required for a complete re-flash of the Gemini PDA with bootloader, a rooted Android partition and Kali-Linux.  
  
_Note: If you would like a different partition layout then follow the official flashing guide [here](http://support.planetcom.co.uk/index.php/Linux_Flashing_Guide). Make sure that the linux partition is at least 6GB.  
With a linux partition created, you can write the image file “linux_root.img” straight into it. Don’t forget to flash the corresponding linux kernel image “linux_boot.img”._  
  
The following steps detail a complete re-flash of a Gemini x27.  
  
### 2. Download and install the drivers and Flash Tool:
### Windows:  
* You can find the latest drivers here: [Windows Flash Tool Drivers](http://support.planetcom.co.uk/download/FlashToolDrivers.zip)  
* Once downloaded, unzip the archive  
* You will find a folder called FlashToolDrivers, open the folder and double click on the Install (install.bat) file.   
* Let the installation run and choose “Yes” when asked to make changes.  
* Now that the drivers have been installed, you can download the latest Windows flash tool:  
[Windows Flash Tool](http://support.planetcom.co.uk/download/FlashToolWindows.zip)  
* Unzip the downloaded zip file containing the Windows FlashTool directory.  
* Next, run "flash_tool.exe" in the FlashToolWindows folder.  
  
### Linux  
Refer to this page for an installation guide on Kali Linux:  
[https://github.com/Re4son/kali-gemini-multistrap-config/wiki/Installing-the-FlashTool-on-Kali](https://github.com/Re4son/kali-gemini-multistrap-config/wiki/Installing-the-FlashTool-on-Kali)  
  
### 3. Backup the current NVRAM partition  
Before flashing the device with a different firmware it is a good idea to backup the current NVRAM partition. This partition stores key information for your Gemini, including the IMEI number.  
If it gets lost or damaged, your Gemini will not be able to take or receive calls.  
  
The provided flash tool is already configured for your Gemini.  
To create a backup of your NVRAM partition, first select the "Scatter-loading file" by pressing the “choose” button and select "Gemini_x27_A20GB_L36GB_Multi_Boot.txt" inside the downloaded and extracted firmware folder.  
You should now see a partitional table similar to this one:  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/Gemini-Partitions-Full-Firmware.png)  
Next go to the “Readback” tab and click on the "Add" button.  
A row will appear in the table as in the following screenshot:  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/NVRAM-Backup-1.png)  
To back up the NVRAM partition, just click the "Read Back" button, connect your Gemini to your PC and power-on the Gemini by pressing the “Esc” button for about a second or two. The flash tool will detect the unit and back up the partition.  
  
  
### 4. Flash the Kali Linux Firmware:  
* Click on the "Download" tab
* Choose the "Scatter-loading file" by pressing the “choose” button as in the following screenshot and select "Gemini_x27_A20GB_L36GB_Multi_Boot.txt" inside the downloaded and extracted firmware folder.  
Ensure that the other settings match the folling:  
    * “Download-Agent” should be set to the file MTK_AllInOne_DA.bin, which is located in the FlashToolWindows or FlashToolLinux folder.  
    * “Scatter-loading file” should be set to the specific scatter file of the firmware that was customized for the Kali-Gem built, which is located in the firmware folder.
* Select the “Firmware Upgrade” option from the drop down menu. This will automatically select all the partitions in the table.  
* Your screen should look like the following screenshot:  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/Gemini-Partitions-Full-Firmware.png)
* To start the flashing process, just click on the big “Download” button, connect your Gemini to your PC and power-on the Gemini by pressing the “Esc” button for about a second or two.  
* Once booting, the flash tool will detect the unit and will start flashing the device with the selected firmware.
* The following screenshot shows a successfully completed flashing process:  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/Gemini-Flashing-Success.png)  
  
### 5. Boot notes
The multi-boot mechanism works as follows:  
Starting from a switched off Gemini, press the Esc (On) key to start the unit until the Gemini vibrates. Once you feel the vibration you can choose the boot mode by pressing the following key combination:  
  
* Boot 1 (Android) : Default booting option when no keys or buttons are pressed.  
* Recovery Mode: Esc (On) is pressed. This will always boot into recovery mode.  
* Boot 2 (Kali Linux): Silver button on the right hand side of the device is pressed.  
* Boot 3 (N/A): Both Esc(On) key and silver button on the right hand side of the device are pressed at the same time.  
Keep the keys/buttons pressed until the screen turns ON  
  
### 6. Logging in for the first time:  
Default username/password:  
root / toor  
kali / kali
* Open terminal, change passwords and run sudo dpkg-reconfigure locales to adjust the settings according to your region  
* LXQT Regionals: Applications -> Preferences -> LXQT settings -> Locale  
* Default Applications: Applications -> Preferences -> LXQT settings -> Session Settings  
* Set “Turn off monitor(s) when lid is closed”: Applications -> Preferences -> LXQT settings -> Power Management  
* Wifi Setup: Applications -> Usual applications -> Internet -> Conman UI Setup  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/kali-gem_connman.png)
* Run “bluetoothctl” on the command line to setup a mouse  
* This image comes with Kali Linux Top10 pre-installed, run “apt update && apt install kali-linux-full”  
  
### 7. Finish Android rooting process:  
Run the pre-installed “Magisk Manager” to complete the rooting process.  
  
### 8.Backing up the Kali Linux root partition:  
To create a backup of your rootfs partition, just click on the “Readback” tab in the flash tool and then on the Add button. A row will appear in the table as in the following screenshot:  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/Image-Backup-1.png)  
  
Double-click on the file name and enter the name and location of the resulting image file.  
In the next screen, change the start address and length to the following values:  
Start Address: 0xc9000000  
Length:  0x8e2700000  
It should look like this screenshot:  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/Image-Backup-2.png)  
  
Click ”OK”  
Click “Readback”  
Connect the Gemini and turn it on by pressing “OK”  
  

### That's all
Please keep in touch by joining us in the [Kali Forums](https://forums.kali.org/).
