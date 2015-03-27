This project is very experimental. Proceed at your own risk. It is highly advised that you are prepared to restore the original [Arduino Mega 2560 STK500v2 bootloader](https://github.com/arduino/Arduino-stk500v2-bootloader/) by using a ISP tool or debugger.

## Prerequisites

I am using Windows 8.1 64-bit, if you are on Windows, you need [Cygwin](https://cygwin.com/) and use Cygwin to install [coreutils](https://www.gnu.org/software/coreutils/). Make sure your system environment PATH variable contains the path to the coreutils binaries.

Cura (website [home](https://software.ultimaker.com/)) (github [repo](https://github.com/daid/Cura)) is required. I am testing using Cura 15.02 and the copies of Marlin that is shipped with that version of Cura.

Install a AVR toolchain, such as WinAVR, MHV AVR Tools, Arduino, or Atmel Studio. There should be a folder in there somewhere called "bin" that contains a file called "avr-objcopy" (avr-objcopy.exe if you are on Windows). Make sure your system environment PATH variable contains the path to the "bin" directory.

Download a copy of **this** repo (preferably one of the release branches).

### Safety Step

If you use un-modified Cura to update the Ultimaker2 with one of my released HEX files, then there is a chance that you can semi-permanently [brick](http://en.wikipedia.org/wiki/Brick_(electronics)) your Ultimaker2. Please read [[how this bootloader works|How this bootloader works]] to understand why.

To prevent this, there are four .py Python scripts in this repo, found under a folder called "installer", and those files can be copied (overwrite) to a folder called "avr_isp" in your Cura installation folder. If you do this, it will prevent this sort of brick from happening.

If you update Cura, you need to do this step again

### Preparing the Makefile

Open the makefile in a text editor, and the top few lines needs to be edited:
* The path to Cura must be specified as a string, the string must not contain any spaces, and ending with no slash
  * Ideally, you should install Cura to a location such that the path to that location contain no spaces
* The name of the Marlin firmware file, because you might own a standard UM2, or a UM2Go, or a UM2Extended, which all require different files
* The serial port name of the Ultimaker2, or leave it as AUTO if you are not sure

### Installing for the first time
Using a command line, navigate to where the files are for **this** repo, run the command

`make firstinstall`

Only do this once, and pray it verifies without error

### Updating Via USB
If you already did the "first install", but for some reason, need to update to a newer firmware via USB cable, then follow these instructions

Edit the makefile appropriately, as before. Using a command line, navigate to where the files are for **this** repo, run the command

`make otherinstall`

Note: this command can also be used if you accidentally removed the SD card bootloader