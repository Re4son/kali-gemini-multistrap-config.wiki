# The installation of the SP Flash Tool on Kali Linux is straight forward:  

1. Install dependencies  
2. Compile SP Flash Tool  
3. Add udev rules  
4. run flash_tool.sh  
  
## 1. Install dependencies  
`sudo apt install libusb-dev libqtwebkit4 qt4-dev-tools libqtwebkit-dev`  

## 2. Compile SP Flash Tool  
`git clone https://github.com/dguidipc/SP-Flash-Tool-src`  
`cd SP-Flash-Tool-src`  
`qmake`  
`make`  
`mv flash_tool Lib`  

## 3. Add udev rules  
We don't want the ModemManager to leave the port alone when connecting the Gemini so we blacklist the device  
`sudo echo 'ATTRS{idVendor}=="0e8d", ENV{ID_MM_DEVICE_IGNORE}="1"' > /etc/udev/rules.d/20-mm-blacklist-mtk.rules`  
`sudo echo 'ATTRS{idVendor}=="6000", ENV{ID_MM_DEVICE_IGNORE}="1"' >> /etc/udev/rules.d/20-mm-blacklist-mtk.rules`  
  
Your ModemManager may be configured to ignore the blacklist so we have to change the configuration from "STRICT" to "PARANOID", which is the same except that PARANOID applies blacklists.  
Check if your ModemManager is started with the filter-policy "strict", i.e.  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/ModemManager.png)  
  
If so, edit "/lib/systemd/system/ModemManager.service" and change "filter-policy=strict" to "filter-policy=paranoid":  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/ModemManager_new.png)  
  
Restart udev:  
`sudo systemctl restart udev`  
  
## 4. run flash_tool.sh  
`cd Lib`  
`sudo ./flash_tool.sh`  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/SP-FlashTool.png)  
### Happy flashing