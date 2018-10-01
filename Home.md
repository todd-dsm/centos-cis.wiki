Welcome to the centos-cis wiki!

temp garbage



Kickstart schtuff:
  * vagrant -> devops
  * generate encrypted pw for ks
  * adding: setfiles is flaking
  * test eth0 restarts

```
#export PACKER_CONFIG="$PACKER_HOME/.packerconfig"
export PACKER_HOME="$HOME/vms/packer"
export PACKER_CACHE_DIR="$PACKER_HOME/iso-cache"
export PACKER_BUILD_DIR="$PACKER_HOME/builds"
export PACKER_LOG='yes'
export PACKER_LOG_PATH='/tmp/packer.log'
#export PACKER_NO_COLOR='yes'
```

```
#export VAGRANT_LOG=debug
export VAGRANT_HOME="$HOME/vms/vagrant"
export VAGRANT_BOXES="$VAGRANT_HOME/boxes"
export VAGRANT_DEFAULT_PROVIDER='virtualbox'
```