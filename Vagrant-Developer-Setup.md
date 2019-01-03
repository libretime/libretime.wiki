Vagrant is used to setup and run contained VMs for testing new development in LibreTime. Under Debian and derivatives, this can be installed by running

```
$ sudo apt install vagrant virtualbox
$ cd <libretime-git>
$ vagrant up ubuntu-bionic --provider=virtualbox
```