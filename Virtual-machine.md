## Ecosystem in a virtual machine ##
### Prerequisites: ###
* Vagrant installed

### Setup ###
* Checkout the repository
* `cd` into the directory (e.g. `cd ecosystem`)
* type `vagrant up`
* wait for the installation process to finish

The virtual machine is now running with all Docker containers created, but they aren't started yet. You can start them up by typing `vagrant reload`, because every time (except the first time) the virtual machine is started, the docker containers will automatically start up.