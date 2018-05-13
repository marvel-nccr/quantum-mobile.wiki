## VirtualBox Problems
* **Problem:** Running the VM yields `VT-x is disabled in the BIOS for both all CPU modes (VERR_VMX_MSR_ALL_VMX_DISABLED)`  
  **Solution:** Enable Virtualization Technology (VTx) and Virtualization Technology Directed I/O (VTd) in your BIOS.
* **Problem:** Running the VM used to work fine, but recently I get an error message `RTR3InitEx failed`

      The VirtualBox kernel modules do not match this version of VirtualBox.
      Executing '/sbin/vboxconfig' may correct this.

  **Solution:** Your OS kernel may have been updated since the installation of VirtualBox. Follow the instructions above in order to recompile the VirtualBox kernel extensions.
* **Question:** How do I install a recent version of VirtualBox on Ubuntu?  
  **Answer:** Download corresponding .deb file from [VirtualBox](https://www.virtualbox.org/wiki/Linux_Downloads) and do `sudo dpkg -i <deb-file>`  
  **Warning:** If you want to run VirtualBox on Ubuntu with Secure Boot enabled, you'll have to [sign the VirtualBox kernel extensions](https://askubuntu.com/questions/914997/install-virtualbox-while-keeping-secure-boot)