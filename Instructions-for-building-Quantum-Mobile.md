**IMPORTANT**: This documentation is now deprecated in favour of: https://quantum-mobile.readthedocs.io/en/latest/developers/build-vagrant.html

## MacOS / Linux

Follow instructions in [README](https://github.com/marvel-nccr/quantum-mobile/blob/master/README.md#build-it-from-scratch).

## Windows

 * Install [Windows Subsystem for Linux](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux)
 * Install VirtualBox under *Windows*
 * Add the following lines to your `.bashrc` in WSL:
   ```bash
   # Enable WSL feature in vagrant
   export VAGRANT_WSL_ENABLE_WINDOWS_ACCESS="1"  
   # Add virtualbox under Windows to $PATH
   export PATH="${PATH}:/mnt/c/Program Files/Oracle/VirtualBox"
   ```
 * Then, follow the usual instructions from the [README](https://github.com/marvel-nccr/quantum-mobile/blob/master/README.md#build-it-from-scratch)

## Miscellaneous

Vagrant keeps information on how to connect in a folder called `.vagrant`.
If you would like to create a new machine, `vagrant destroy` will remove the `.vagrant` folder and allow you to create a new VM (note: you may want to keep a copy in case you want to reconnect later).