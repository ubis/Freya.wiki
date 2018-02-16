## Building and installing ##

---

[TOC]

### 0. Requirements

* A computer with Go supported operating system (Windows, Linux or OS X)
* Ability to use keyboard and mouse*
* MariaDB database (you can use [XAMPP](https://www.apachefriends.org/index.html) package)
* CABAL EP8 Client (BR, EU, NA any nation client should work. We use this [client](http://forum.ragezone.com/f459/ep8-repack-prerelease-923613/))
* Some patience

*Pretty sure you already got this.

---

### 1. Installing Go

Now I will not show exactly what to do, as it is quite easy. Download Go tools from [here](https://golang.org/dl/).
You can read more about installation [here](https://golang.org/doc/install).

### 2. Cloning repository

First of all, there might be a few questions:

*Do I need to install Git?*
*Which branch I should clone?*

To clone repository, you do not need to have a Git client. You can just navigate to [branches](https://bitbucket.org/ubis/freya/downloads/?tab=branches) and download the branch you want.

There is no stable branch, at the moment. ```Development``` branch is main, active branch. You should always download this branch.

### 3. Setting GOPATH

In order to compile Freya, first, you need to set GOPATH to Freya's directory root.

#### Windows

To set GOPATH on Windows, you need to run Command Prompt(cmd.exe). Click Start and type 'cmd' (without quotation marks) or press: start_key + r and type: 'cmd' (without quotation marks).

Let's say you have downloaded development branch and unzipped to: ```C:\Users\User\Downloads\Freya``` (in this directory you can see ```src```, ```sql``` folders), so you will need to use this as a GOPATH.

Now type:

```
#!bash
set GOPATH=C:\Users\User\Downloads\Freya
```

You can also check GOPATH and other stuff with ```go env``` command.


#### Linux / OS X

Use the following command: ```export GOPATH=$HOME/Downloads/Freya```.

Also you can verify your new GOPATH with ```go env``` command.


### 4. Building Freya

Now you can start building! But first, fetch all required libraries with the following commands:

```
go get -v loginserver
go get -v gameserver
go get -v masterserver
```

And then, build it:

```
go install -v loginserver
go install -v gameserver
go install -v masterserver
```

After building has been completed, you should see a bin folder, where all executables are kept.

### 5. Installing MariaDB database

Just download the [XAMPP](https://www.apachefriends.org/index.html) or [WampServer](http://www.wampserver.com/en/) package. Both will work. And they will have PHPMyAdmin installed     aswell which will help you to manage databases.

You could also download a raw MariaDB installation file from [here](https://mariadb.org/).

**Note: MariaDB is a fork of MySQL**. For now, both are compatible. You could use MySQL instead of MariaDB.

Thats it! Now head over to [Restoring database](https://bitbucket.org/ubis/freya/wiki/Restoring%20database) page.