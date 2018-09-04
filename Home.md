# Kali-Gemini architecture overview:

## Bootloader:  
[LK (Little Kernel)](https://github.com/littlekernel/lk/wiki/Introduction)  
[Gemini-LK](https://github.com/dguidipc/gemini-lk)  
  
## Kernel:  
[https://github.com/dguidipc/gemini-android-kernel-3.18](https://github.com/dguidipc/gemini-android-kernel-3.18)  
  
## Root filesystem builder:  
[Multistrap](https://wiki.debian.org/Multistrap)  
  
## Apt repositories:  
Kali, kali-rolling (http://http.kali.org/kali)  
Gemini, buster (http://gemian.thinkglobally.org/buster) - To be depreciated

## Linux / Android integration for hardware support:  
[https://halium.org/](https://halium.org/)
  
![](https://halium.org/img/architecture.png)  
  
### We are using [lxc containers](https://linuxcontainers.org/) instead of chroot  