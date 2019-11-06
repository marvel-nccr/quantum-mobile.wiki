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

## Other FAQs
 1. **I want to create a custom version of the Quantum Mobile**

    Follow instructions [here](../How-to-extend-Quantum-Mobile-or-create-a-custom-version)

  1. **I want to share a folder of my computer into the Quantum Mobile** 

     When you start the Quantum Mobile, there are various icons at the bottom right of the VM window;
     one of these (often the third one) is to setup shared folders.
     (If the VM is stopped, you can find also these settings in the "Settings" of the Virtual Machine, under the tab "Shared folders"). Right click on it and select `Shared folder settings`. Then:

     - Click on the right on the button with a folder and a + symbol, and setup a new shared folder:

       - in `Folder Path`, select `Other...` and pick a folder on your host computer
       - on `Folder Name`, pick a name that will be used to refer to this folder in Quantum Mobile - in this example, we use the string `SHARED_FOLDER`
       - you can select `Auto-mount` and `Make permanent`, if you wish
       - under `Mount point`, indicate a folder in the VM where you want the folder to appear in Quantum Mobile. Make sure first that an empty folder exists. In this example, we choose `/host-folder`.
     
     - Go in Quantum Mobile and check if the folder has been mounted and you see the files from the host machine. If this is not the case, in a terminal run:
       ```
       sudo mount -t vboxsf SHARED_FOLDER /host-folder
       ```
       (adapt the `Folder Name` and the `Mount point` according to what you selected above).
     - You should now be able to access files from the host machine. 
     - **IMPORTANT NOTE**: if you want to [create an OVA to share the modified VM with others](../How-to-extend-Quantum-Mobile-or-create-a-custom-version), remember to unmount the folder and remove them from the VM shared folder settings, otherwise these will be exported in the OVA for all other users.
