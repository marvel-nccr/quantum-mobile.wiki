## Suggested approach: automation via ansible
The suggested way is to automate the creation of a version and the installation of your codes via an ansible role, as described [here](../Creating-and-testing-roles), and then recreate the Quantum Mobile from scratch.

Benefits of this approach:
- You can decide to remove pieces from the Quantum Mobile to make the size smaller (e.g. if you don't need some of the simulation codes)
- If you need to recreate the VM latter with a different version of some of the codes, this can be done automatically and you don't have to do it from scratch (e.g. because you forgot to add something in the VM, or to prepare a new version in a few months)
- Other people can benefit from your work (e.g. the additions might become part of a future Quantum Mobile release)

## Manual approach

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