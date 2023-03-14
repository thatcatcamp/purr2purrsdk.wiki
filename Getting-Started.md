
# Hardware

Almost any USB NFC card reader can be used that presents a serial interface to the OS.  Known to work are:

- Advanced Card Systems ACR122U

All of these devices use a relatively old chip (CH340) to present a USB-to-Serial device that is automatically detected by Linux and the BSD kernel OSX runs.  *If you are using Windows - be aware that recent updates have changed the WHQL requirements and the vendor driver will no longer work.*  

If you wish to use Windows - dust off an old copy of Windows 7 or the first wave of Windows 10 releases (build number will be 15xx) and install the vendor WHQL driver from [http://www.wch-ic.com/search?q=CH340&t=downloads](http://www.wch-ic.com/search?q=CH340&t=downloads)  (yes, that is http://)

# Software Set Up

Windows will normally plug-and-play drivers for this card.

For Debian-based Linux:

```
apt-get install libusb-dev build-essential pcsc-tools python3 python3-pip swig flex libpcsclite-dev libusb-1.0-0-dev libusb-1.0-doc
# opensc-pkcs11 libpcsclite-dev
git clone --recursive https://salsa.debian.org/rousseau/CCID.git
cd CCID
./bootstrap
./configure
make

apt install build-essential  libpam-pkcs11 pcscd pcsc-tools python3 python3-pip swig libpcsclite-dev



```