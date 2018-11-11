# Kali-Gem Installation Guide  
  
These steps will install Kali Linux on the Gemini PDA 4G with the following partition table:  
1. Android (rooted) 16 GB  
2. Kali Linux 40 GB  
3. Empty  
The installation requires a Windows PC (Linux should work too).  
  
### 1. Download and extract the Kali-Gem firmware folder available here:  
<tbd>  
The folder contains all files required for a refresh of the Gemini PDA but a complete re-flash may not be required to install Kali Linux.  
If you have already a linux partition that is at least 6GB, you can write the image file “linux_root.img” straight into it. Don’t forget to flash the corresponding linux kernel image “linux_boot.img”.  
 The following steps detail a complete reflash.  
  
### 2. Download and install the Flash Tool:  
* You can find the latest drivers here: [Windows Flash Tool Drivers](http://support.planetcom.co.uk/download/FlashToolDrivers.zip)  
* Once downloaded, unzip the archive  
* You will find a folder called FlashToolDrivers, open the folder and double click on the Install (install.bat) file.   
* Allow the installation to complete by clicking “Yes” when asked to make changes.  
* Now that the drivers have been installed, you can download the latest Windows flash tool:  
[Windows Flash Tool](http://support.planetcom.co.uk/download/FlashToolWindows.zip)  
* Once downloaded the Windows FlashTool, please unzip it to reveal the FlashToolWindows folder.  
* Next, run the flash tool by double clicking on flash_tool (flash_tool.exe) file in the FlashToolWindows folder.  

### 3. Back up the current NVRAM partition  
Before flashing the device with a different firmware it is a good idea to backup the current NVRAM partition. This partition stores key information for your Gemini, including the IMEI number. If it gets lost or damaged, your Gemini will not be able to take or receive calls.  
  
The provided flash tool is already configured for your Gemini. To create a backup of your NVRAM partition, just click on the “Readback” tab and then on the Add button. A row will appear in the table as in the following screenshot:  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/NVRAM-Backup-1.png)  
  
### 4. Flashing the Kali Linux Firmware:  
Use the “choose” button as in the following screenshot to load the scatter file that you will find inside the downloaded firmware. In particular:  
“Downlad-Agent” should be set to the file MTK_AllInOne_DA.bin, which is located in the FlashToolWindows or FlashToolLinux folder.  
“Scatter-loading file” should be set to the specific scatter file of the firmware that was customised for the Kali-Gem built, which is located in the firmware folder.
Your screen should look like the following screenshot:  
<tbd>  
  
Select the “Firmware Upgrade” option from the drop down menu. This will automatically select all the partitions in the table.  
To start the flashing process, just click the big “Download” button, connect your Gemini to your PC and restart the Gemini by pressing the “Esc” button.  
Once booting, the flash tool will detect the unit and will start flashing the device with the selected firmware.
The following screenshot shows a successfully completed flashing process:  
<tbd>  
  
### 5. Boot notes
The multi-boot mechanism works as follows.
Starting from a switched OFF Gemini, press the Esc (On) key to start the unit until the Gemini vibrates. Once you feel the vibration you can choose the boot mode by pressing the following key combination:  
  
* Boot 1 (Android) : Default booting option when no keys or buttons are pressed.  
* Recovery Mode: Esc (On) is pressed. This will always boot into recovery mode.  
* Boot 2 (Kali Linux): Silver right-end side button is pressed.  
* Boot 3 (N/A): Both Esc(On) key and silver right-end side button are pressed at the same time.  
Keep the keys/buttons pressed until the screen turns ON  
  
### 6. Logging in for the first time:  
Default username/password:  
root / toor
gemini / gemini
* Open terminal, change passwords and run sudo dpkg-reconfigure locales to adjust the settings according to your region  
* LXQT Regionals: Applications -> Preferences -> LXQT settings -> Locale  
* Default Applications: Applications -> Preferences -> LXQT settings -> Session Settings  
* Set “Turn off monitor(s) when lid is closed”: Applications -> Preferences -> LXQT settings -> Power Management  
* Wifi Setup: Applications -> Usual applications -> Internet -> Conman UI Setup  
* “bluetoothctl” to setup a mouse  
* This image comes with Kali Linux Top10 pre-installed, run “apt update && apt install kali-linux-full”  
  
### 7. Finish Android rooting process:  
Install “Magisk Manager” to complete the rooting process:  
[https://magiskmanager.com/](https://magiskmanager.com/)  
  
### 8.Backing up the Kali Linux root partition:  
The current version of Kali-Gem relies on third party repositories for essential libraries that are not perfectly in sync with the Kali Linux release schedule, which could break the GUI.  
Best to only run “apt full-upgrade” when it’s been tested and after having backed up the rootfs partition.  
To create a backup of your rootfs partition, just click on the “Readback” tab in the flash tool and then on the Add button. A row will appear in the table as in the following screenshot:  
<tbd>  
  
Double-click on the file name and enter the name and location of the resulting image file.  
In the next screen, change the start address and length to the following values:  
Start Address: 0xc9000000  
Length:  0x8e2700000  
It should look like this screenshot:  
<tbd>  
  
Click ”OK”  
Click “Readback”  
Connect the Gemini and turn it on by pressing “OK”  
  
### 9. Upgrades  
Some essential packages are currently pulled from a third party repository and some packages offered by that repository are undesired. All these packages have been pinned through the files “/etc/apt/preferences.d/gemian” and “/etc/apt/preferences.d/kali” and should not be installed from the wrong repository.  
However, to make sure that nothing slips through the net, please follow these steps when upgrading:  
Run “apt update && apt list --upgradable | grep gemian”  
Ensure that all packages that contain a local version string “gemian” are upgraded from “unknown”, not “kali-rolling”, and have a local version string containing “gemian”. E.g.  
This is ok:  
libpulse-mainloop-glib0/buster 11.2+gemian+0~20180521075154.8~1.gbp66290f [upgradable from: 11.1]  
  
This is NOT OK:  
libpulse-mainloop-glib0/kali-rolling 12.0-1 arm64 [upgradable from: 11.1+gemian+0~20180521075154.8~1.gbp66290f]  
Hang in there for a while until the upgrade can be pulled from the gemian repo.  


