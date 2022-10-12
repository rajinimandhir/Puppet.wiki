# Lab 01: Shell Script Simulation for SCM

## What you will learn from this lab
In this lab, we are going to simulate an SCM Tool using a Shell Script.
- Create a shell script that can install packages, create a user.
- For packages use nginx as a package.
- For username take `JOE` as a user and create a home directory for same.
- Make this script idempotent, so whenever we execute this, it will check for the changes and if required, only it will make the change.

**Bonus Lab:- Add the support to take multiple packages and users as argument.**

## Instructions to perform this lab (Part-1 install package)
- Create a file eg. installPackage.sh
```bash
touch installPackage.sh
chmod +x installPackage.sh
```

- Add script to check weather a package is present or not. You can do it using below script
```bash
if ! which $1 > /dev/null 2>&1;
then
    echo  "Not Installed"
else
    echo "$1 is already installed"
fi
```

- Add script to check your platform and install package accordingly
```bash
if [  -n "$(uname -a | grep Ubuntu)" ];
then
    sudo apt-get update && sudo apt-get upgrade
    sudo apt-get install $1 
else
    sudo yum update
    sudo yum install $1
fi
```

- Combine both the scripts. And final script will look like below:
```bash
if ! which $1 > /dev/null 2>&1;
then
    echo  "Installing $1"
    if [  -n "$(uname -a | grep Ubuntu)" ];
    then
        sudo apt-get update && sudo apt-get upgrade -y
        sudo apt-get install $1 -y
    else
        sudo yum update
        sudo yum install $1
    fi
else
    echo "$1 is already installed"
fi
```

- Run the script
```bash
./installPackage.sh nginx
```

![](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/installingNignx.jpg)

- Run script once more to check installation
```bash
./installPackage.sh nginx
```

![](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/InstalledNginx.jpg)

## Instructions to perform this lab (Part-2 add user)

- Create a file eg. adduser.sh
```bash
touch adduser.sh
chmod +x adduser.sh
```

- Add script to check weather user is present
```bash
if cat /etc/passwd | grep $1 
then
    echo "user is already present"
else
    echo "Creating user and home directory"
    sudo useradd -m $1        
fi
```

- Run to create user and check for existing user
```bash
bash adduser.sh joe
```

![](https://github.com/OT-TRAINING/Puppet/blob/images/images/day01/addUser.jpg)

# Thank You
