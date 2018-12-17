# Install Mile Node And Mile Shell with RPM

To get the latest Mile Node and Mile Shell versions check [GitHub repository](https://github.com/mile-core/mile-files).

## Install Mile Node

Download and install Mile Node:

```
$ rpm -ivh https://github.com/mile-core/mile-files/blob/master/mile-<version>.x86_64.rpm?raw=true
```
Where `<version>` is the version of Mile Node (e.g. `0.4x-56`).

Check Mile Node installation:

```
$ rpm -qi mile
```

### Install Mile Node from local RPM package

Download required version from GitHub:

```
$ wget -O mile-<version>.x86_64.rpm https://github.com/mile-core/mile-files/blob/master/mile-<version>.x86_64.rpm?raw=true
```

Install downloaded version of Mile Node:

```
$ rpm -ivh mile-<version>.x86_64.rpm
```

Update Mile Node (in case Mile Node was installed before):

```
$ rpm -Uvh https://github.com/mile-core/mile-files/blob/master/mile-<version>.x86_64.rpm?raw=true
```

Where `<version>` is the version of Mile Node (e.g. `0.4x-56`)

### Uninstall Mile Node

```
$ rpm -e mile
```

## Install Mile Shell 

Download and install Mile Shell:

```
$ rpm -ivh https://github.com/mile-core/mile-files/blob/master/mileshell-<version>.x86_64.rpm?raw=true
```
Where `<version>` is the version of Mile Shell. (e.g. `0.4x-4`)


Check Mile Shell installation:

```
$ rpm -qi mileshell
```

### Install Mile Shell from local RPM package

Download required version from GitHub:

```
$ wget -O mileshell-<version>.x86_64.rpm https://github.com/mile-core/mile-files/blob/master/mileshell-<version>.x86_64.rpm?raw=true
```

Install downloaded version of Mile Shell:

```
$ rpm -ivh mileshell-<version>.x86_64.rpm
```

Update Mile Shell (in case Mile Shell was installed before):

```
$ rpm -Uvh https://github.com/mile-core/mile-files/blob/master/mileshell-<version>.x86_64.rpm?raw=true
```
Where `<version>` is the version of Mile Shell (e.g. `0.4x-4`).

### Uninstall Mile Shell:

```
$ rpm -e mileshell
```