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

**Note:** when examples are required, this wiki will use [puppet](https://github.com/jeff1evesque/machine-learning/wiki/Puppet) as the configuration management application