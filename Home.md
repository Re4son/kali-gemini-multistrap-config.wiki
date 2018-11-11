# Kali-Gemini architecture overview:  
![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/2018.11-Kali-Gem_medium.jpg) 
  
## Status
This project is currently an unsupported "Technology Preview", i.e. it is a fully working prototype but not ready for series production as the efforts required for maintenance and support is not sustainable.  
  
## HW Overview  
![](https://re4son-kernel.com/wp-content/uploads/Gemini-HW-Overview.png)  

MediaTek Deca Core Helio, either the X25 or X27 chipset  
CPU: 2x Cortex A72 @2.6GHz, 4x Cortex A53 @2.0GHz, 4x Cortex A53 @1.6GHz,  
GPU: ARM Mali T880 MP4 @875MHz  
  
## Operating Systems:
Multiboot - any 1,2, or 3 of the following: Android, rooted Android, Sailfish, Debian, Kali Linux  
  
## Bootloader:  
[Gemini-LK](https://github.com/dguidipc/gemini-lk) version of [LK (Little Kernel)](https://github.com/littlekernel/lk/wiki/Introduction)  

## Partitions:  
![](https://re4son-kernel.com/wp-content/uploads/Gemini-Partitions.png)  
  
## Kernel:  
[Re4son-Kernel](https://github.com/Re4son/gemini-kali-linux-kernel-3.18) fork of [https://github.com/dguidipc/gemini-android-kernel-3.18](https://github.com/dguidipc/gemini-android-kernel-3.18)  
  
## Root filesystem builder:  
[Multistrap](https://wiki.debian.org/Multistrap)  
  
## Apt repositories:  
Kali, kali-rolling (http://http.kali.org/kali)  
Re4son, kali-gem (http://http.re4son-kernel.com/re4son)

## Linux / Android integration for hardware support:  
[https://halium.org/](https://halium.org/)
  
![](https://halium.org/img/architecture.png)  
  
### We are using [lxc containers](https://linuxcontainers.org/) instead of chroot  
### Linux Android conflicts:
* Linux UID/GID must aviod clashing with Android UID's & GID's defined in 
[android_filesystem_config.h](https://android.googlesource.com/platform/system/core/+/master/libcutils/include/private/android_filesystem_config.h)
  
## Display Manager:  
[Simple Desktop Display Manager (SDDM)](https://github.com/sddm/sddm/) for better HiDPI support

## Desktop Environment:  
Lightweight Qt Desktop Environment (LXQt) for its light weight and HiDPI support  
  
## Standard Packages:  
Kali: kali-defaults kali-menu desktop-base kali-linux-top10 kali-root-login <standard lxqt environment>  
Gemini: hybris-usb lxc-android libhybris drihybris glamor-hybris xserver-xorg-video-hwcomposer pulseaudio-module-droid libpulse0 pulseaudio ofono repowerd xss-lock gemian-lock gemian-leds cmst connman-plugin-suspend-wmtwifi  
  
## Users:  
kali/kali  
root/toor  

![](https://github.com/Re4son/kali-gemini-multistrap-config/raw/pictures/kali-gem_desktop.png)