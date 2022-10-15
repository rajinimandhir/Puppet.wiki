# Lab06: Puppet Ordering 

## In this lab, We are going to learn about Puppet ordering.

- Use require, to create a file and insert content in it.
- Add a comment in /etc/ssh/sshd_config and use require to ensure ssh service is running
  `I am Puppet`.
- Use chaining arrows instead of require"
 
### Use require, to create a file and insert content in it.

- Install stdlib module, we will require it of file_line
```bash
sudo puppet module install puppetlabs-stdlib
```

- Create file.pp and add content
```bash
include stdlib

file { '/tmp/testfile.txt':
     ensure => present
     }

file_line { 'test_line':
     line => 'awesome',
     path => '/tmp/testfile.txt',
     require => File['/tmp/testfile.txt'],
     }
```

- Run and check for changes

### Add a comment in /etc/ssh/sshd_config and use require to ensure ssh service is running
    `I am Puppet`.

```bash
include stdlib

package { 'openssh-server':
   ensure => present,
   }

file_line { 'test_line':
   line => '# I am Puppet',
   path => '/etc/ssh/sshd_config',
   require     =>  Package['openssh-server'],
   }

service { 'sshd':
   ensure => running,
   enable => true,
   require => File_Line['test_line'],
   }
```

### Use chaining arrows instead of require
```bash
include stdlib

package { 'openssh-server':
    ensure => present,
    }

-> file_line { 'test_line':
    line => '# I am Puppet',
    path => '/etc/ssh/sshd_config',
    }

-> service { 'sshd':
    ensure => running,
    enable => true,
    }
```

# Thank You

