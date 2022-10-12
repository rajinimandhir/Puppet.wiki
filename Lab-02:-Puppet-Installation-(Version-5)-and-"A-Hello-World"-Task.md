# Lab 02: Puppet Installation (Version 5) and "A Hello World" Task

## In this lab, we will install and configure Puppet on the system.
- Install puppet5 on the system and verify the version.
- Create a notify task that will print **`Hello, World!`**.

### Part-1: Install puppet5 on the system and verify the version.

<p> To install the puppet we need to follow the below steps: </p>

```bash
wget https://apt.puppetlabs.com/puppet-release-bullseye.deb
sudo dpkg -i puppet-release-bullseye.deb
sudo apt-get update
```

```bash
sudo apt-get install puppet
```

**And to Check the Version Run below command.**
```bash
puppet --version
```

### Part-2: Create a notify task which will print **`Hello, World!`**.

- Create a file hello.pp
```bash
touch hello.pp
```

- Paste below code
```bash
notify { 'greeting':
      message => 'Hello, World!',
}
```

- Run using command
```bash
puppet apply hello.pp
```

![](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/hello.jpg)

# Thank You