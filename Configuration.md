## Configuration ##

---

[TOC]

### 0. Requirements

* Compiled server binaries and a working MariaDB database server (if you do not have at least one yet, please go back to [Building and installing](https://bitbucket.org/ubis/freya/wiki/Building%20and%20installing) page.

---

### 1. Configuration

Configuration file for every server is in `project_dir/cfg` directory. Each server has different configuration.

For this reason, there are different pages for explaining configuration options for each server.

* [Login Server Configuration](https://bitbucket.org/ubis/freya/wiki/Login%20Server%20Configuration)
* [Game Server Configuration](https://bitbucket.org/ubis/freya/wiki/Game%20Server%20Configuration)
* [Master Server Configuration](https://bitbucket.org/ubis/freya/wiki/Master%20Server%20Configuration)

After finishing configuration, you can head over to `project_dir/bin` directory and launch all servers. The order does not matter.

Change ip's in the client configuration(internal.txt or language.enc) and you should be ready to go!

**Note: if something is not working, please check logs.** They are in `project_dir/logs`. You can create issues with attached log files to get help.