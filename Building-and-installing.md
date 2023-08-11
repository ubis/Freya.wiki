## Building and installing ##

---

## You can get pre-built development snaphots [here](https://github.com/ubis/Freya/actions).

### 0. Requirements

* A computer with Go & Make supported operating system (Windows, Linux or OS X)
* Ability to use keyboard and mouse*
* MariaDB database (you can use [XAMPP](https://www.apachefriends.org/index.html) package)
* CABAL EP8 Client (BR, EU, NA any nation client should work. We use this [client](http://forum.ragezone.com/f459/ep8-repack-prerelease-923613/))
* Some patience

*Pretty sure you already got this.

---

### 1. Installing Go & Makefile

Now I will not show exactly what to do, as it is quite easy. Download Go tools from [here](https://golang.org/dl/).
You can read more about installation [here](https://golang.org/doc/install).

Though Make is not really required, but it helps to build Freya with just one command.
Usually Make is available on Unix based OS (Linux inc.), if not, look up to your package manager and install with it.

As for Windows, you could use Windows build [here](https://gnuwin32.sourceforge.net/packages/make.htm) or Cygwin or something else...

### 2. Cloning repository

First of all, there might be a few questions:

*Do I need to install Git?*
*Which branch I should clone?*

To clone repository, you do not need to have a Git client. You can just navigate to [branches](https://github.com/ubis/Freya/branches) and download the branch you want.

There is no stable branch, at the moment. ```Development``` branch is main, active branch. You should always download this branch.

### 3. Building Freya

Now you can start building! Just type `make` while in Freya directory.

Or, if you do not have Make, you could build servers individually:

```
go build -v -o ./bin/loginserver ./cmd/loginserver
go build -v -o ./bin/gameserver ./cmd/gameserver
go build -v -o ./bin/masterserver ./cmd/masterserver
```

After building has been completed, you should see a bin folder, where all executables are kept.

### 4. Installing MariaDB database

Just download the [XAMPP](https://www.apachefriends.org/index.html) or [WampServer](http://www.wampserver.com/en/) package. Both will work. And they will have PHPMyAdmin installed     aswell which will help you to manage databases.

You could also download a raw MariaDB installation file from [here](https://mariadb.org/).

**Note: MariaDB is a fork of MySQL**. For now, both are compatible. You could use MySQL instead of MariaDB.

Thats it! Now head over to [Restoring database](https://github.com/ubis/Freya/wiki/Restoring-database) page.