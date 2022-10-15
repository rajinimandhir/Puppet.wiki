# Lab 07: Variables, Facters and Templates

## In this lab, we are going to learn the concepts about Variables, Facter, and Templates.

- Extend the module created by you guys and define a user name and group name as variables.
- Apply the puppet to see if there is any change or not. Try to change the value of the variable and apply it again.
- Create a module for Nginx installation and configuration.
- Use facters for OS family and add the fact-value in the HTML page.
- Create a template for the index.html page of Nginx and substitute your name as a variable in it.

**Bonus Lab:- Add IP of the system and domain name entry in /etc/hosts using factors. Also, try to create a template for nginx.conf.**

### Extend the module created by you guys and define a user name and group name as variables.

- move to yourmodule/manifests/init.pp and add parameters to class
```bash
class createuser ($groupname, $username)
{
    group { addgroup:
        name => $groupname,
        ensure => 'present',
    }

user {  adduser:
        name => $username,
        ensure => present,
        groups     => $groupname,
        managehome => 'false',
   }

}
```
- Move to {YOUR_MODULE}/examples/init.pp and call the class
```bash
class { createuser:
     groupname => "abc",
     username => "bart",
  }
```

### Apply the puppet to see if there is any change or not. Try to change the value of the variable and apply it again.
```bash
sudo puppet apply /usr/share/puppet/modules/createuser/examples/init.pp
```
- Cross-check creation of group and user

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day02/lab7_1.jpg)

- Add more users and groups by changing variable values

### Create a Class for Nginx Installation and Configuration. (Facters)

- Create a class, and give it your name. Here you are defining a class
```bash
class nginx {
  package { 'nginx':
     ensure => present
     }
  service { 'nginx':
     ensure => running,
     require => Package['nginx'],
     }
  file { '/var/www/html/index.nginx-debian.html':
     ensure  => present,
     replace => true,
     content => $facts['os']['family'],
     }
  }
```

- Declare the class
```bash
class { 'nginx': 
  }
```

### Create a Class for Nginx Installation and Configuration. (Templates)

- Create a class, give it your name. Here you are defining a class
```bash
class nginx {
  $nameofmine = 'Abhishek'
  package { 'nginx':
     ensure => present
     }
  service { 'nginx':
     ensure => running,
     require => Package['nginx'],
     }
  file { '/var/www/html/index.nginx-debian.html':
     ensure  => present,
     replace => true,
     content => epp('/tmp/dummy.html.epp'),
     }
  }
```

- Inside the /tmp/dummy.html.epp, add these lines

```
Welcome to <%= $nginx::nameofmine %>
```

- Declare the class
```bash
class { 'nginx': 
  }
```
