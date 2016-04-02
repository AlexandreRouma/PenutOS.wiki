# Welcom to the wiki !!!

PenutOS is a 32bit (consol based) operating system that I developpe for fun. I decided
to upload it so other people could play around with it since i tried the keep the code as simple as possible !

I've created a bunch of usefull scripts to help you build the OS:

* install_requierments.sh: Installs GCC, NASM and QEMU
* Shell_Here.sh: Starts a terminal in the current directory ! (so you dont have to CD to it !)
* run_in_qemu.sh: Run the compiled OS in qemu


## How to compile

Double click on Shell_Here.sh and type: `make`



## How to run in QEMU

Well, you just have to double click on run_in_qemu.sh  ...

or launch Shell_Here.sh and type `qemu PenutOS.img`



## How to run on real hardware

!!! I WILL NOT BE RESPONSIBLE FOR DAMAGE ON ANY OF YOUR COMPUTERS !!!

!!! DO IT A YOUR OWN RISK (even if it's cool ^^) !!!

Well, it's realy easy ! here are all steps:

* 1) Format the drive you want to boot the OS from.
* 2) Launch Shell_Here.sh
* 3) type `sudo dd if=PenutOS.img  of=/dev/[Your Device]`


## TODO

* Add file management for FAT
* Add a Soundcard drive (for now, it uses the PC speaker)
* (MAYBE: Make a graphic driver for VESA)
* Add networking
* Add the possibility to run standard ELF executables
* Add the possibility to run OEX (my format) executables



## Usefull links

* [File descriptions](https://github.com/AlexandreRouma/PenutOS/wiki/Description-of-files)
* [OSDev, a very usefull website for OS Developpement](http://wiki.osdev.org/Main_Page)