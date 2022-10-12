# Lab 03: Puppet Resources

## In this lab, we will learn how we can use Puppet resources:

- Execute Puppet Resources command to get information of `JOE` user created by you.
- Execute Puppet Resources command to get all packages information and observe the output.
- Create a package resource to install Nginx and vim on the system.
- Use file resources and update the Nginx HTML page with the content:
    `Hello There, My name is <YOUR-NAME>`
- Use the service resource to reload the service and see if your Nginx page is updated.
- Create a /etc/hosts entry for your system IP and <YOUR-NAME>.puppetlearn.com and make sure you don't overwrite the content.
- Install puppet-lint on the system and execute it against the resources.

**Bonus Lab:- Create a resource to stop the Nginx service and remove the package from the system.**

## Instructions to Perform this Lab

### Execute puppet resources command to get information of `JOE` user created by you.
```bash
puppet resource user joe
```
![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/image1.jpg)

### Execute puppet resources command to get all packages information and observe the output.
```bash
puppet resource package
```
![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/image2.jpg)

### Create a package resource to install nginx and vim on the system.
- Add script to install nginx package
```bash
package { 'nginx':
   ensure => present
   }
```

- Declare the nginx service. Service resources manage daemons, or background processes, on the server. The ensure attribute tells Puppet what state the service should in 
```bash
service { 'nginx':
   ensure => running,
   require => Package['nginx'],
   }
```
![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/image3.jpg)

### Use file resources and update the Nginx HTML page with the content:
    `**Hello There, My name is <YOUR-NAME>**`

```bash
file { '/var/www/html/index.nginx-debian.html':
   ensure  => present,
   replace => true,
   content => '<h1> Hello There, My name is Aastha </h1>',
   }
```
![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/image4.jpg)

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/image5.jpg)

### Create a /etc/hosts entry for your system IP and `foobar.com` and make sure you don't overwrite the content.
- Create  puppet file host.pp and Add below code.
```bash
touch host.pp
```

```bash
host { 'foo':
   name         => 'foobar.com', 
   ensure       => 'present',
   comment      => 'foobar.com', 
   host_aliases => 'fooserver',
   ip           => '1.2.3.4',
   target       => '/etc/hosts',  
   }
```

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/image6.jpg)

![Output](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/image7.jpg)