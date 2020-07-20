## Versions to check/update

* [Vagrant](https://www.vagrantup.com/downloads.html)
* Vagrant [vbguest plugin](https://github.com/dotless-de/vagrant-vbguest) (`vagrant plugin update`)
* [bento/ubuntu-18.04](https://app.vagrantup.com/bento/boxes/ubuntu-18.04) Vagrant image (`vagrant box update`)
* [Virtual Box](https://www.virtualbox.org/wiki/Downloads)
* QM codes
  * [Quantum Espresso](https://gitlab.com/QEF/q-e/tags)
  * [cp2k](https://github.com/cp2k/cp2k/releases)
  * [siesta](https://gitlab.com/siesta-project/siesta/-/releases)
  * [yambo](https://github.com/yambo-code/yambo/wiki/Releases-(tar.gz-format))
  * [fleur](https://www.flapw.de/master/downloads/)
  * [wannier90](https://github.com/wannier-developers/wannier90/releases)
  * [bigdft](https://gitlab.com/l_sim/bigdft-suite/-/releases)
* [AiiDA packages on PyPI](https://pypi.python.org/pypi?%3Aaction=search&term=aiida&submit=search)
* Quantum Mobile itself

## Building the VM

```
vagrant up
```

In case the build is interrupted at some point, continue with
```
./setup_ansible.sh
ansible-playbook playbook.yml --tags cp2k,siesta,...
```

## After building the VM

All items listed here are candidates for automation.

* Possibly restart the VM if you are not logged in (on still cannot log in once logged out ...)
* Doubleclick on the Desktop symbols to show the icons
* clear bash history: `cat /dev/null > ~/.bash_history && history -c && exit`
* restart VM to clear content of `/tmp`
* run `ansible-playbook playbook.yml --tags ubuntu_desktop,qm_customizations,simulationbase --extra-vars "clean=true"`
* `./compact_hd.sh`
* `./create_image.sh`
* upload to object store
  * `openstack object create marvel-vms INSTALL_<version>.txt`
  * `openstack object create marvel-vms quantum_mobile_<version>.ova`
* Prepare release:
  * update `CHANGELOG.md`
  * Commit changes of quantum-mobile repository to `develop` branch
  * merge into `master`
  * `git tag 19.12.0RC1 && git push --tags`
  * [draft new release](https://github.com/marvel-nccr/quantum-mobile/releases/new), copying content of `INSTALL_...` file and `CHANGELOG.md`
  * replace URL to object store by [bit.ly](bit.ly) shortlink

Extra modifications for QM 20.03.1:
 * delete examples/ icon on desktop
 * fix issue with clipboard not working (#112)
 * fix issue with rabbitmq not shutting down (#111)