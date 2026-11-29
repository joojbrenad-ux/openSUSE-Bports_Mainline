# openSUSE-Bports_Mainline
Unofficial openSUSE ports for Android or Mobile Devices using Mainline Linux Kernel, Plasma Mobile Environment GUI and More.

For devices that have QCDT, use a mainline kernel to make the porting process easier. For devices that use WCNSS, create a script to be launched via systemd so that Wi-Fi can initialize.

To build the RootFS, use Podman or Docker to adapt it for your device and include the desired packages, as well as your graphical interface (note that Plasma Mobile is neither recommended nor required for this project). Also, add your Device Tree Blob and kernel modules (in `/lib/modules`), and finally, create the Initrd.

For system initialization, we recommend using U-Boot to boot openSUSE (this is not mandatory; you may use your device's existing bootloader without needing a secondary one). ATTENTION: We will not be held responsible for any damage to the devices of users who choose to use this project to run Linux on their phones. Therefore, please think carefully before installing Linux Mobile/openSUSE-Bports_Mainline on your device. Furthermore, please do not use your primary, everyday phone for this project; always use a secondary device or one that you no longer use. You have been warned.
