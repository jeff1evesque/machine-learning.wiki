##Overview

Vagrant is a software that creates, and configures [virtual development environments](http://en.wikipedia.org/wiki/Development_environment_(software_development_process)), by acting as a [wrapper](http://en.wikipedia.org/wiki/Wrapper_library) for virtualization applications such as:

- [VirtualBox](https://www.virtualbox.org/)
- [VMware](http://www.vmware.com/)
- [KVM](http://en.wikipedia.org/wiki/Kernel-based_Virtual_Machine)

More specifically, Vagrant allows virtual environments to be recreated in a repeatable fashion.  This is useful when applications are shared between developers, and environment consistency is needed.

Additionally, Vagrant supports various [configuration management](http://en.wikipedia.org/wiki/Configuration_management) (CM) applications to provision more granular system configurations.  The following are a few CM applications that Vagrant supports:

- [Puppet](https://puppetlabs.com/)
- [Ansible](http://www.ansible.com/home)
- [Chef](https://www.chef.io/chef/)
- [Salt](http://saltstack.com/)

Lastly, tools such as [Jenkins](https://jenkins-ci.org/), or [Travis](https://travis-ci.org/) can be incorporated within a Vagrant box, which allow automated [unit testing](http://en.wikipedia.org/wiki/Unit_testing).  This can be useful, if automated unit testing is incorporated into pull requests for versioning systems like [github](https://github.com/).

**Note:** when examples are required, this wiki will use Puppet as the configuration management application, and VirtualBox as the virtualization application.

###Installation

One requirement of Vagrant, is the implementation of a virtualization application.  As noted earlier, VirtualBox will be chosen.  Therefore, the following shows how to install the required components for Vagrant on a debian (i.e. Ubuntu) based machine:

```bash
wget https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.2_x86_64.deb
sudo dpkg --install vagrant_1.7.2_x86_64.deb
sudo apt-get install dkms
```

**Note:** the [`dkms`](http://packages.ubuntu.com/trusty/dkms) package ensures that VirtualBox host kernel modules (`vboxdrv`, `vboxnetflt`, and `vboxnetadp`) are properly updated if the linux kernel version changes during the next apt-get upgrade.

###Configuration

When implementing Vagrant to reproduce virtualization environments, there are generally two important components:

- [Boxes](http://docs.vagrantup.com/v2/boxes.html): the package format for vagrant environments.
- [Vagrantfile](http://docs.vagrantup.com/v2/vagrantfile/): describes the type of machine, and how to configure, and provision them.
- [Provisioning](http://docs.vagrantup.com/v2/provisioning/index.html): generally optional, and useful for granular system configuration.

####Boxes

Vagrant Boxes are the package format used within vagrant environments, and similar in concept to [tarbals](http://en.wikipedia.org/wiki/Tar_%28computing%29), or the [zip](http://en.wikipedia.org/wiki/Zip_%28file_format%29) file format.  Specifically, a vagrant box is a virtual environment compressed into a standard format, using the `.box` file-extension.  This allows virtual environments to be reloadable in a reliable, and consistent manner.

There are two ways to obtain vagrant boxes.  The first involves using one already created.  This can be as simple as searching from the Atlas [public repository](https://atlas.hashicorp.com/boxes/search).  However (the second), sometimes it is preferred to create a custom vagrant box.