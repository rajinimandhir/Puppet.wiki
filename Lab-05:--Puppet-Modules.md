# Lab 05:  Puppet Modules

## In this Lab, We are going to learn the concept of Puppet Modules.

- Create a directory structure for the module with your name.
- Try to print the module-path using the puppet command.
- Create a manifest to create 2 users and 1 one group. Make sure both users should belong to the same group.
- Verify the changes on the system, if the users are created or not.

**Bonus Lab:- Create a module for Nginx installation just like you have created for user creation.**

## Instructions to perform this lab

### Create a directory structure for the module with <YOUR-NAME>.
```bash
puppet module generate author-modulename --skip-interview
```

**Note:- Ignore the errors**

### Try to print the module path using the puppet command.
```bash
puppet config print modulepath
```
### Create a manifest to create 2 users and 1 one group. Make sure both users should belong to the same group

- Make changes to manifests/init.pp
```bash
class createuser {
  group { 'supercool':
     ensure => 'present',
     }

  user { 'rocco' :
     ensure => present,
     groups     => ['supercool'],
     managehome => 'true',
     }	

  user { 'jojo' :
     ensure => present,
     groups     => ['supercool'],
     }
  }

class { 'createuser': }
```

Copy the module to the location of module storage.

```shell
sudo mv createuser /usr/share/puppet/modules
```

Verify the module

```shell
sudo puppet apply -e "include createuser"
```

### Verify the changes on the system, if the users are created or not.

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/lab05_image1.jpg)

# Thank You