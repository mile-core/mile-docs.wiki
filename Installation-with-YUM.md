# Install Mile Node and Mile Shell with YUM


## Install from remote repository
### Add Mile YUM repository

Create mile.repo file...
```
$ vi /etc/yum.repos.d/mile.repo
```
...and paste the following content to the file:
```
[mile]
name=Mile Unity Foundation
gpgcheck = 0
enabled=1 
baseurl=https://repo.mile.global/mainnet/
``` 

### Install/update Mile Node

```
$ yum install mile
```

### Install/update Mile Shell

```
$ yum install mileshell
```

## Download packages manually and install

To get the latest Mile Node and Mile Shell versions check [GitHub repository](https://github.com/mile-core/mile-files).

### Download Mile Node package from GitHub: 

```
$ wget -O mile-<version>.x86_64.rpm https://github.com/mile-core/mile-files/blob/master/mile-<version>.x86_64.rpm?raw=true
```
Where `<version>` is the version of Mile Node.

### Install Mile Node from local package:

```
$ yum localinstall ./mile-<version>.x86_64.rpm
```
Where `<version>` is the version of of downloaded Mile Node.



### Download Mile Shell package from GitHub: 

```
$ wget -O mileshell-<version>.x86_64.rpm https://github.com/mile-core/mile-files/blob/master/mileshell-<version>.x86_64.rpm?raw=true
```
Where `<version>` is the version of Mile Shell.

### Install Mile Shell from local package:

```
$ yum localinstall ./mileshell-<version>.x86_64.rpm
```
Where `<version>` is the version of of downloaded Mile Node.
