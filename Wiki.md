h1. Welcome

This is the wiki of *pySiLibUSB* - SILAB USB device application programming interface

h1. Support

Please file a new bug report / feature request "here":https://github.com/SiLab-Bonn/pySiLibUSB/issues/new.

h1. Installation

h2. libusb library

Information on the libusb library is available "here":https://github.com/libusb/libusb/wiki and "here":http://www.libusb.info/.

* Linux:
  Use package manager to install libusb:
  <pre>apt-get install libusb-1.0-0</pre>or
  <pre>yum install libusb</pre>*Note:* Adding a udev rule is mandatory to gain access to the USB device. The udev rule needs to be placed in @/etc/udev/rules.d/@. Examples are available in the "/udev":https://github.com/SiLab-Bonn/pySiLibUSB/tree/master/udev folder.

* Windows:
**  USB Driver
    Download "Zadig":http://zadig.akeo.ie/ and select USBpix device (USB ID 5312 0200 (Vendor ID, Prduct ID)) and WinUSB driver and press "Install Driver" button (if no device is shown, select Options -> List all devices).
**  Libusb API
    Download and extract "libusb 1.0.21":https://sourceforge.net/projects/libusb/files/libusb-1.0/libusb-1.0.21/libusb-1.0.21.7z/download. Copy libusb-1.0.dll (32-bit: \MS32\dll\, 64-bit: \MS64\dll\) into your C:\Windows\System32 directory.
    *Note:* Select the driver according to your operating system architecture (e.g. 64-bit driver and 64-bit Python on 64-bit operating system)

* OSX:
** "Homebrew":http://brew.sh (recommended):
    Install homebrew.
    If necessary, install Xcode and the command line tools:
    <pre>xcode-select &#45;&#45;install</pre>Then run the following command to install libusb:
    <pre>brew install libusb</pre>Run the following command to uninstall libusb:
    <pre>brew uninstall libusb &#45;&#45;force</pre>
** "MacPorts":http://www.macports.org:
    Install MacPorts.
    Then run the following command to install libusb:
    <pre>sudo port install libusb</pre>Then run the following commands to make the libusb library available:
    <pre><code>
    ln -s /opt/local/lib/libusb-1.0.a /usr/local/lib
    ln -s /opt/local/lib/libusb-1.0.dylib /usr/local/lib
    ln -s /opt/local/lib/libusb-1.0.0.dylib /usr/local/lib</code></pre>Run the following command to uninstall libusb:
    <pre>sudo port -f uninstall libusb</pre>

h2. USB 3.0 Support

USB 3.0 is supported on all platforms. Please click "here":https://github.com/libusb/libusb/wiki#Supported_Environments for more details.

Please make sure to update your Windows controller drivers to the latest version. Click "here":https://github.com/libusb/libusb/wiki/Windows#USB_30_Support for more details.