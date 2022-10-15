# Lab 04: Puppet Classes

## In this lab, We are going to learn the concepts of Puppet classes:

- Create a class called nginx.
- In the nginx class, please do these things:-
    - Installation of nginx
    - Make sure the nginx service is activated and started
    - Update the HTML page with content `Puppet Classes`.
    - Restart the nginx service

**Bonus Lab:- Create a class to stop nginx service, remove the HTML file**

## Instructions to perform this Lab

- Create a class, give it your name. Here you are defining a class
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
     content => '<h1> Puppet Classes </h1>',
     }
  }
```

- Declare the class
```bash
class { 'nginx': 
  }
```

# Thank YOU