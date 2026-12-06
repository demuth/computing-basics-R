---
title: "Accessing DUNE gpvms with VNC"
teaching: 20 #teaching time in minutes
exercises: 2 #exercise time in minutes
---
<!--output: html_document--><!--should go in preamble, not sure-->

:::::::::::::::::::::::::::: questions

 - How do I set up a secure and remote VNC session on the dunegpvms?

:::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::: objectives

 - Understand virtual network computing techniques

::::::::::::::::::::::::::::::::::::::::

## Introduction


``` r
print("hello world!")
```

``` output
[1] "hello world!"
```


``` output
[1] "December 06, 2026 at 03:11:12 UTC"
```
Testing inline printing 

This report was generated at 03:11:12 AM local time.

[R Markdown Cookbook](https://pkg.yihui.org/rmarkdown-cookbook/update-date)

For Widows users, see the 
[Windows Setup instructions](Windows.md)

From this file which is in episodes, reference learners/Windows.md as [Windows Setup](../learners/Windows.md)

VNC (Virtual Network Computing) is a graphical desktop-sharing system that uses the Remote Frame Buffer protocol to remotely control another computer. See [Wikipedia VNC][wikivnc]. 
This document uses [Ken Herner’s work][kensvnc].

For some, command line control of a personal computer and navigation of the file structure via a terminal emulator is natural, while others find it to be cumbersome.  For those who use modern windowing environments, say MacOS 27 (Golden Gate), Windows 11, or the latest LTS version on Ubuntu, might prefer the WYSIWYG environments with mouse clicked drop-down menus and the like for their DUNE data analysis workflows.

As the High Performance Computing (HPC) environment is key for both interactive and batch processing of large cloud datasets, it only makes sense to utilize a windowing system, for example when developing analysis code, verification of data via CERN’s root software framework with analysis and histograms remotely displayed, knowing that ample horse power resides on the HPCs at Fermilab, and while you are instead comfortably home.

Virtual Network Computing (VNC) is a graphical desktop-sharing system that allows you to remotely control one computer (the server) from another device (the client/viewer) over a network. It transmits mouse and keyboard events from the client to the server and sends screen updates back, enabling full remote control. [[Reference]](https://discover.realvnc.com/what-is-vnc-remote-access-technology).

To pipe an entire windowing pane from a general purpose virtual machine (gvpm), for example dunegpvm14.fnal.gov, some hand shaking and configuration is needed. Here we outline the steps to configure and set up for remote analysis sessions. SSH Tunneling also could work.

The goal is to securely pipe an analysis session while on and using the HPC infrastructure at FNAL to your personal computer at home, for example. Running root for analysis of ntuple data is a good first test, where when logged on to a gpvm we broadcast homewards histogram plots. 

GNOME is a standard core graphical interface layer that manages windows, application launching, and notifications native to Linux operating systems. It is novel to control the gvpm globally interconnected system while sitting at your remote workspace, but managing the entire interface layer has proved overkill, and we suggest using the lighter weight system, [iceWM](https://en.wikipedia.org/wiki/IceWM).  

The iceWM is launched from the dunegpvm, and securely piped to your remote computer. There is no need to install iceWM on your personal computer, instead we extend it from the HPC and enjoy that FNAL manages the software; below, install notes seeded on [Ken Herner’s document][kensvnc].

Starting from your personal computer, we build a dunegpvm connector script in your .ssh directory located in your home directory. If needed, from your computer’s terminal:
```bash
macprompt$ cd
macprompt$ mkdir .ssh 
macprompt$ cd .ssh
macprompt$ emacs -nw config-dunegpvmHH
```

![xterm window image](fig/dune-vnc-figs/dune-vnc-fig1.png){alt='xterm window displayed'}

Create the file `config-dunegpvmHH` with the following content (but for your User)

```bash
Host dunegpvm??
  HostName %h.fnal.gov
  User demuth
  ForwardAgent yes
  ForwardX11 yes
  ForwardX11Trusted yes
  GSSAPIAuthentication yes
  GSSAPIDelegateCredentials yes
```

![xterm window image](fig/dune-vnc-figs/dune-vnc-fig2.png){alt='xterm window displayed'}

Having this, connect to `dunegpvm14` using your version of the `config-dunegpvmHH`:

```bash
$ ssh -F ~/.ssh/config-dunegpvmHH dunegpvm14
```

![xterm window image](fig/dune-vnc-figs/dune-vnc-fig3.png){alt='xterm window displayed'}


Here is my session window when I source Dom’s `setupVNCNew.sh` to start the VNC.

![xterm window image](fig/dune-vnc-figs/dune-vnc-fig4.png){alt='xterm window displayed'}

<!-- 
<img src="fig/dune-vnc-figs/dune-vnc-fig4.png"
     alt="Session window"
     width="500">
-->

A localhost reference must still be added to your local `config-dunegpvmHH` file, to do so, and while on the dunegpvm of your choice, (run) source Dom’s shell script to start the server:
```bash
$ source /nashome/d/dbrailsf/setupVNCNew.sh
```

![xterm window image](fig/dune-vnc-figs/dune-vnc-fig5.png){alt='xterm window displayed'}

Note the `LocalFoward/localhost` line now listed, which is to be appended to your local file config-dunegpvmHH located in your personal computer’s .ssh; add/save the last line that was generated on the HPC, here mine reads: `LocalForward 5901 localhost:11564`.

Save your edits and verify that that your LocalForward/localhost was inserted in your config-dungpvmHH file (located in your .ssh directory on your personal computer):
```bash
$ more ~./ssh/config-dunegpvmHH dunegpvm14
```

![xterm window image](fig/dune-vnc-figs/dune-vnc-fig6.png){alt='xterm window displayed'}

Now in a fresh terminal window, connect to one of the virtual machines, 01-14:

```bash
$ kinit demuth@FNAL.GOV
$ ssh -F ~./ssh/config-dunegpvmHH dunegpvm14
```

<!--
![Seen above on an xterm window image](fig/dune-vnc-figs/dune-vnc-fig7.png)
-->

<img src="fig/dune-vnc-figs/dune-vnc-fig7.png"
     alt="Session window"
     width="500">
   
     
You need to do some configuration on the server side, let’s start with adding a `.vnc` directory in your `$HOME` on the dunepgvm:

```bash
$ mkdir .vnc
$ cd .vnc
$ touch xstartup
$ emacs -nw xstartup
```

Create xstartup using the following content:

```bash
#!/bin/sh

[ -r /etc/sysconfig/i18n ] && . /etc/sysconfig/i18n
export LANG
export SYSFONT

unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS

. /etc/X11/xinit/xinitrc-common
exec $CK_INIT_SESSION $SSH_AGENT icewm-session || \
exec $CK_INIT_SESSION $SSH_AGENT icewm-session

[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
xsetroot -solid grey
xterm -geometry 80x24+10+10 -ls -title "$VNCDESKTOP Desktop" &
icewm-session &
```

Note the `icewm-session references`, and save your edits. Change the xterm -geometry if you want. Alter file permissions as: 
```bash
$ chmod a+x xstartup
```

Create a config file for tigervnc:
```bash
$ cd $HOME
$ mkdir .config
$ mkdir .config/tigervnc
$ touch .config/tigervnc/config
$ emacs -nw .config/tigervnc/config
```

Edit the file adding the following:

```bash
session=icewm-session
securitytypes=vncauth,tlsvnc
# geometry=2000x1200
localhost
alwaysshared
```

Knife the # to uncomment the geometry line if desired.  Save and more it (or less it) to verify:

```bash
$ more .config/tigervnc/config
```

Another three files to build on the dunegpvm:

```bash
$ cd $HOME
$ pwd
$ touch .config/baloofilerc
$ emacs -nw .config/baloofilerc
```

Contents of baloofilerc are:

```bash
[General]
dbVersion=2
first run=true
[Basic Settings]
Indexing-Enabled=false
```

Save edits and verify visually:
```bash
$ more .config/baloofilerc
```

Create a second config file:

```bash
$ touch .config/akonadi_indexing_agentrc
$ emacs -nw .config/akonadi_indexing_agentrc
```

Contents of akonadi_indexing_agentrc:

```bash
[General]
agentIndexingVersion=5
dirtyCollections=
initialIndexingDone=true
```

Save edits and verify visually:
```bash
$ more .config/akonadi_indexing_agentrc
```

Create a third config file:
```bash
$ touch .config/akonadi/akonadiserverrc
$ emacs -nw .config/akonadi/akonadiserverrc
```

Contents of `akonadiserverrc`:

```bash
[Debug]
Tracer=null

[%General]
Driver=QMYSQL

[QMYSQL]
Host=
Name=akonadi
Options="UNIX_SOCKET=/run/user/NNNNN/akonadi/mysql.socket"
ServerPath=/usr/libexec/mysqld
StartServer=false
```

Where the `UNIX_SOCKET NNNNN` must be determined for the individual by running at the `dunegpvm` command line prompt:

```bash
$ id -u
```

Save edits and verify visually (see that the last line StartServer=false is there).

```bash
$ more .config/akonadi/akonadiserverrc
```

Add an 8 character vnc password for security, from the command line on the dunegpvm type

```bash
$ vncpasswd
```

The vnc password you set will be entered in a window prompt on your personal computer.

Okay, now to log off of the gpvm

```bash
$ exit
```

You might open a fresh terminal window on your personal computer, and reconnect to your favorite DUNE gpvm, I type:

```bash
$ pwd
$ kinit demuth@FNAL.GOV
$ ssh -F ~./ssh/config-dunegpvmHH dunegpvm14
```

Verify your login was successful, and return to your personal computer opening an xterm window.

macOS includes a native Screen Sharing app that can connect to any standard VNC server using an IP address (localhost → 127.0.0.1).

```bash
$ open vnc://localhost:5901
```
     
![xterm window image](fig/dune-vnc-figs/dune-vnc-fig8.png){alt='xterm window displayed'}

From this, you can verify that your listening for a connection on port 5901

```bash
$ lsof -i :5901
```


![xterm window image](fig/dune-vnc-figs/dune-vnc-fig9.png){alt='xterm window displayed'}

Upon launching `open vnc://localhost:5901`, you should receive a notification via a pop-up window on your personal computer:

![Mac popup window image](fig/dune-vnc-figs/dune-vnc-fig10.png){alt='popup window displayed'}

This is the 8 character password you set on the dunegpvm via the vncpasswd command.

On Mac, under settings, General, Screen Sharing and Remote Management should be on. These look like:

![Mac window image](fig/dune-vnc-figs/dune-vnc-fig11.png){alt='popup window displayed'}


On mac, open 🍎>System Settings, Remote Management, set On, Anyone may request permission to control screen On, VNC viewers may control screen with password On, Always show Remote Management status in menu bar On. Here also, you want to set the Password to the one you set on the dunegpvm via the vncpasswd. Screen Sharing was first turned on but control was delegated to Remote Management that was updated. See image below.


![Mac configuration window image](fig/dune-vnc-figs/dune-vnc-fig12.png){alt='popup window displayed'}

![Mac warning window image](fig/dune-vnc-figs/dune-vnc-fig13.png){alt='popup window displayed'}

Ultimately, the iceWM session window opens on your local computer.

![Remote VNC session window image showing a launched terminal window](fig/dune-vnc-figs/dune-vnc-fig14.png){alt='session window displayed'}

Try running a ROOT session in the terminal window VNC, see:
https://dune.github.io/computing-basics/setup#sl7-version


![VNC ROOT setup and run window image](fig/dune-vnc-figs/dune-vnc-fig15.png){alt='session window displayed'}

![VNC ROOT session window image](fig/dune-vnc-figs/dune-vnc-fig16.png){alt='session window displayed'}

Once configured, future accesses are nearly seamless, for me these look like:
```bash
mymac> $ kinit username@FNAL.GOV
mymac> $ ssh -F ~/.ssh/config-dunegpvmXX dunegpvm14
gpvm#> $ source /nashome/d/dbrailsf/setupVNCNew.sh
mymac> $ open vnc://localhost:5901
mymac> $ lsof -i :5901
mymac> Enter vnc pwd in pop-up when iceVM session window appears
gpvm#> Utilize resources provided through the iceWM interface
mymac> When completed, use corner red window button to close
gpvm#> ps aux | grep vnc | grep 5664
gpvm#> kill PID →if you own the process; PID is a 4-6 digit #
```

Alternative scheme using ssh Tunneling:

```bash
$ ssh -L 5901:localhost:17369 dunepgvm14.fnal.gov
```


![The Carpentries Workbench Rocks!](https://raw.githubusercontent.com/carpentries/logo/master/Badge_Carpentries.svg){alt='Blue Carpentries hex person logo with no text.'}

[wikivnc]: https://en.wikipedia.org/wiki/VNC
[kensvnc]: https://wiki.dunescience.org/wiki/DUNE_Computing/Using_VNC_Connections_on_the_dunegpvms
