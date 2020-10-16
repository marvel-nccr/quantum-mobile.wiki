**IMPORTANT**: This documentation is now deprecated in favour of: https://quantum-mobile.readthedocs.io/en/latest/users/faq.html

## VirtualBox How To
 1. **How do I set up a shared folder between the VM and my host?**
    1. Stop the VM
    1. Add your folder in Machine => Settings => Shared Folders => Add Folder Icon
    1. Choose "host" as the "Folder Name" (should be lowercase)
    1. tick "Automount" (leave mount path free)
    1. Start VM. The folder will appear in `/media/sf_<folder_name>`

    **Warning:** Do not *distribute* VM images with enabled shared folders. Since VirtualBox can only share absolute paths on the host machine, users who don't have the particular path you shared will run into errors.

 1. **How do I change the keyboard layout from the default (US English keyboard)?**
    1. In the top right corner of your desktop, click on the down arrow to show the settings menu, and then click on the bottom-right icon showing a wrench and a screwdriver. This will open the Ubuntu "Settings" panel.
    1. On the left list, select "Region & Language"
    1. On the right, under "Input Sources", click on the "+" button.
    1. Click on the three vertical dots to see more choices for the keyboard layout.
    1. Start typing your language or layout name (e.g. "Spanish", "French", ...)
    1. If the keyboard layout still does not show up, click on "Other". Now you should see a full list of layouts that match what you wrote.
    1. Select the layout you want (often there are various variants depending on how you want to manage special symbols, accented letters, etc.). Then click on the green button "Add" that will appear at the top-right of the "Add an Input Source" window.
    1. Now you can choose the layout via the small menu on the top right of your desktop (it should show 'en' currently, for the default English US layout). If you prefer, you can remove any other input source from the list and only keep the one you want to use. 

 1. **How do I install a recent version of VirtualBox on Ubuntu?**  
    Download corresponding .deb file from [VirtualBox](https://www.virtualbox.org/wiki/Linux_Downloads) and do `sudo dpkg -i <deb-file>`  
    **Warning:** If you want to run VirtualBox on Ubuntu with Secure Boot enabled, you'll have to [sign the VirtualBox kernel extensions](https://askubuntu.com/questions/914997/install-virtualbox-while-keeping-secure-boot)

 1. **Icons and text are small on high-resolution screens. How do I enlarge them?**  
    Increase the scale factor in Machine => Settings => Display => Scale Factor

 1. **How to enable Audio?**  
    1. Stop the VM
    1. Go to Machine => Settings => Audio
    1. Tick "Enable Audio" and select your desired Audio driver.
    1. Start the VM.


 1. **How do I manage VirtualBox from the command line (e.g. when running Quantum Mobile on a remote computer)?**
    1. Start VM: ``VBoxManage startvm "Quantum Mobile 20.03.1" --type headless``
    1. Enter VM: ``ssh -p 2222 max@127.0.0.1``  
       Note: 2222 is the standard port. Use ``VBoxManage showvminfo "Quantum Mobile 20.03.1" | grep 'Rule'`` to check the port for your VM.
    1. Stop VM: ``VBoxManage controlvm "Quantum Mobile 20.03.1" acpipowerbutton``


## VirtualBox installation/startup issues

 1. **Downloading over an instable network**  
    If your network connection is unstable or very slow and you are unable to download the Quantum Mobile image in one go, consider using a download manager that can resume downloads, [such as the `curl` / `wget` command line utilities](https://superuser.com/a/529951/345438).

 1. **Importing the VM results in an error** `NS_ERROR_INVALID_ARG (0x80070057)`  
    This [may indicate that your hard disk is full](https://www.virtualbox.org/ticket/18343).
    Do you have enough disk space to accommodate both the Quantum Mobile image *and* the extracted image (sizes reported in the [installation instructions of the release]((https://github.com/marvel-nccr/quantum-mobile/releases)))?

 1. **Running the VM yields an error** `VMDK: Compressed image is corrupted`  
    Your image file is corrupted - try downloading it again.  
    You can verify the integrity of the image by computing its md5 hash (`md5sum <filename>`) and comparing the result to the hash provided on the [release page](https://github.com/marvel-nccr/quantum-mobile/releases).

 1. **Running the VM yields** `VT-x is disabled in the BIOS for all CPU modes (VERR_VMX_MSR_ALL_VMX_DISABLED)`  
    Enable Virtualization Technology (VTx) and Virtualization Technology Directed I/O (VTd) in your BIOS.

 1. **I start the Quantum Mobile, but I only get a black screen**

    You probably have VirtualBox version 5. You need VirtualBox 6.x to run Quantum Mobile. Upgrade your VirtualBox and try again.

 1. **Running the VM used to work fine, but recently you start getting errors `RTR3InitEx failed`**

        The VirtualBox kernel modules do not match this version of VirtualBox.
        Executing '/sbin/vboxconfig' may correct this.

    The kernel of your host OS may have been updated since the installation of VirtualBox. Follow the instructions above in order to recompile the VirtualBox kernel extensions.

 1. **On Ubuntu hosts, you get an error** `Kernel driver not installed`  
    Stackoverflow has [some help](https://askubuntu.com/questions/920689/how-to-fix-modprobe-vboxdrv-error-in-virtualbox) on this.

 1. **Installation of VirtualBox fails on macOS High Sierra/Mojave**
    1. Go to System Preferences => Security & Privacy
    1. Click the ‘Allow’ button at the bottom. 
    1. Re-run the installer.
    
    [More detailed instructions by Matthew Palmer](https://matthewpalmer.net/blog/2017/12/10/install-virtualbox-mac-high-sierra/index.html).


## VirtualBox issues at runtime (performance, graphics, ...)

**IMPORTANT** Preliminary tests indicate that VirtualBox 6.1 (released Dec 10th, 2019) addresses at least one of the longstanding graphics issues. Please upgrade.

 1. **In xcrysden (and other software using OpenGL), menus are hidden behind the 3d canvas.**  
    Unfortunately, this is an [open VirtualBox issue](https://www.virtualbox.org/ticket/11596#comment:4). Workaround is to disable 3d acceleration:
    1. stop VM
    2. Machine => Settings => Display => Untick "Enable 3d acceleration"  

 1. **On macOS hosts, the content of the VirtualBox window stays in place when dragging it using the window bar.**  
    Minimize the window and maximize it again.

 1. **On VirtualBox 6, [graphics becomes super slow after a few minutes](https://jsephler.co.uk/slow-laggy-poor-graphics-performance-linux-guest-virtualbox-6-0/).**  
    1. stop VM
    2. Machine => Settings => Display => Graphics Controller => Select "VMSVGA"
    
 1. **VM interrupts WiFi connection and asks for password of `vagrant` user**  
    Password is `vagrant`.

 1. **VM not able to connect to internet on cable connection** 
    (network icon in bottom right corner shows `ADAPTER NAT 1: cable disconnected`)
    1. stop VM
    2. Machine => Settings => Network => Tick "Cable Connected"
