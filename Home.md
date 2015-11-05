## Welcome to the Cloudogu ecosystem! ##

The Cloudogu ecosystem consists of a set of tools, each of them contained in their own Docker container.

**Get started:**
* Create a [virtual machine](https://github.com/cloudogu/ecosystem/wiki/Virtual-machine) running the ecosystem by simply typing `vagrant up` and, after it has started, `vagrant reload`  or 
* Set up all provided docker containers on your machine by running `./install.sh`.

**Prerequisites:**
* Runs best on Debian- or Ubuntu-based operating systems. Ubuntu 14.04 (Trusty Tahr) is used in the virtual machine.
* Vagrant: [vagrantup.com](https://www.vagrantup.com/)
* Docker: [docker.com](https://www.docker.com/)


Docker startup mechanism:
* Docker daemon is started on boot via the /etc/init/docker.conf Upstart script.
* All docker containers are started (based on their dependencies) via /etc/init/ces-\<name\>.conf scripts.