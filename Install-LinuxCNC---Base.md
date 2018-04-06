# Debian Installation

The installation of the base LinuxCNC System is pretty forward.
Just download the pre-packaged Debian ISO from [linuxcnc.org](http://linuxcnc.org/docs/2.7/html/getting-started/getting-linuxcnc.html), write the iso to an installation medium and boot from it.
To create the bootable device (usually a USB stick) I'd recommend the great tool [UNetbootin](https://unetbootin.github.io/) (works for Linux, MacOs and also Windows).

_The following screenshots are taken from the installation on a virtual machine._

* As said before, it's really straight forward: In the boot menu, choose _"Install (Graphical)"_
  ![Installation Step 1](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-1.png)

* The installer loads the required files from the installation medium
  ![Installation Step 2](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-2.png)

* Then choose your appropriate country and language settings
  ![Installation Step 3](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-3.png)
  ![Installation Step 4](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-4.png)
  ![Installation Step 5](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-5.png)
  ![Installation Step 6](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-6.png)
  ![Installation Step 7](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-7.png)
  ![Installation Step 8](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-8.png)

* ... installer loads again some files ...
  ![Installation Step 9](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-9.png)

* Enter the hostname for this machine
  ![Installation Step 10](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-10.png)

* Enter your domain name if any (no problem if it's empty)
  ![Installation Step 11](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-11.png)

* Enter your name (it's the full name not the username)
  ![Installation Step 12](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-12.png)

* Enter your desired username and password
  ![Installation Step 13](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-13.png)
  ![Installation Step 14](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-14.png)

* Partition disks. I've choosen _use entire disk_ as I only have a single virtual disk.
  If you have more disks, be careful what you do here!
  ![Installation Step 15](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-15.png)
  ![Installation Step 16](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-16.png)
  ![Installation Step 17](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-17.png)
  ![Installation Step 18](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-18.png)

* You're almost done! The system now gets installed this may take a while.
  ![Installation Step 19](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-19.png)
  ![Installation Step 20](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-20.png)

* After the installation completes, reboot the PC and remove the installation media.
  The next time the boot menu should look like:
  ![Installation Step 21](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-21.png)

* As soon as the login screen shows up, enter your credentials and login
  ![Installation Step 22](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-22.png)

* This dialog shows just after the first login. It's handy to select _Use default config_, then the default desktop menu bars are created.
  ![Installation Step 23](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-23.png)


... and we're done!

![Installation Step 24](https://github.com/PeterMue/ZX45-LinuxCNC-assets/raw/master/images/debian-install/step-24.png)

# Update

Right after the installation you should check if there are any updates available and install them.
Open a terminal and run:

`sudo apt-get update && sudo apt-get upgrade -y`


***

* 