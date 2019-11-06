## VirtualBox How To
 1. **How do I set up a shared folder between the VM and my host?**
    1. Stop the VM
    1. Add your folder in Machine => Settings => Shared Folders => Add Folder Icon
    1. Choose "host" as the "Folder Name" (should be lowercase)
    1. tick "Automount"
    1. Start VM. The folder will appear in `/media/sf_<folder_name>`

    **Note:** For some reason, Automount is broken in QM 19.09 (using VirtualBox 6).
    You can manually mount the shared folder from within Quantum Mobile using the following commands:

       ```
       mkdir /home/max/shared
       sudo mount -t vboxsf -o uid=1001 host /home/max/shared
       ```

    **Warning:** Do not *distribute* VM images with enabled shared folders. Since VirtualBox can only share absolute paths on the host machine, users who don't have the particular path you shared will run into errors.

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

## VirtualBox installation/startup issues

 1. **Running the VM yields an error** `VMDK: Compressed image is corrupted`  
    Your image file is corrupted - try downloading it again.  
    You can verify the integrity of the image by computing its md5 hash (`md5sum <filename>`) and comparing the result to the hash provided on the [release page](https://github.com/marvel-nccr/quantum-mobile/releases).

 1. **Running the VM yields** `VT-x is disabled in the BIOS for both all CPU modes (VERR_VMX_MSR_ALL_VMX_DISABLED)`  
    Enable Virtualization Technology (VTx) and Virtualization Technology Directed I/O (VTd) in your BIOS.

 1. **I start the Quantum Mobile, but I only get a black screen**
    You probably have VirtualBox version 5. You need VirtualBox 6.x to run Quantum Mobile. Upgrade your VirtualBox and try again.

 1. **Running the VM used to work fine, but recently you start getting errors `RTR3InitEx failed`**

        The VirtualBox kernel modules do not match this version of VirtualBox.
        Executing '/sbin/vboxconfig' may correct this.

    The kernel of your host OS may have been updated since the installation of VirtualBox. Follow the instructions above in order to recompile the VirtualBox kernel extensions.

 1. **On Ubuntu hosts, you get an error** `Kernel driver not installed`  
    Stackoverflow has [some help](https://askubuntu.com/questions/920689/how-to-fix-modprobe-vboxdrv-error-in-virtualbox) on this.

 1. **Installation fails on macOS High Sierra/Mojave**
    1. Go to System Preferences => Security & Privacy
    1. Click the ‘Allow’ button at the bottom. 
    1. Re-run the installer.
    
    [More detailed instructions by Matthew Palmer](https://matthewpalmer.net/blog/2017/12/10/install-virtualbox-mac-high-sierra/index.html).


## VirtualBox issues at runtime (performance, graphics, ...)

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

## How to extend Quantum Mobile or create a custom version
The suggested way is to automate the creation of a version and the installation of your codes via an ansible role, as described [here](../Creating-and-testing-roles), and then recreate the Quantum Mobile from scratch.

Benefits of this approach:
- You can decide to remove pieces from the Quantum Mobile to make the size smaller (e.g. if you don't need some of the simulation codes)
- If you need to recreate the VM latter with a different version of some of the codes, this can be done automatically and you don't have to do it from scratch (e.g. because you forgot to add something in the VM, or to prepare a new version in a few months)
- Other people can benefit from your work (e.g. the additions might become part of a future Quantum Mobile release)

However, if you just want to do minor modifications (for instance: just add some PDF on the Desktop or add a simple executable/tool), you can following this *manual* procedure:
- Download and start an appropriate version of Quantum Mobile
- Start it and do the modifications you need (add new files, install new codes, ...)
- Create a new image, containing the exact content of the virtual machine that you have just been working on:
  - Stop the VM (perform a clean shutdown from the Ubuntu menu), wait for the VM window to close
  - In the main VirtualBox window, select the VM, and rename it with a clear short and specific name
  - With the VM still selected, in the File menu choose "Export Appliance". Default parameters should be ok but feel free to adapt them to your needs.
  - This will create a new OVA file that you can share. After it is created it, you might want to test reimporting it (maybe on a different computer), to check that it works correctly.

We suggest to be careful not to put too many things in the VM, to avoid to create a final OVA image that is very big (one of the most common problems of people using Quantum Mobile is missing disk space...). For instance, if you compile a code, remove the source code (unless you need them) and keep only the final executables.

In all cases, we appreciate if you can acknowledge that your custom machine has been adapted from the Quantum Mobile.