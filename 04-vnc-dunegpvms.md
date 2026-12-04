---
title: "Accessing DUNE gpvms with VNC"
teaching: 20 #teaching time in minutes
exercises: 2 #exercise time in minutes
output: html_document
---

:::::::::::::::::::::::::::: questions

 - How do I set up a secure and remote VNC session on the dunegpvms?

:::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::: objectives

 - Understand virtual network computing techniques

::::::::::::::::::::::::::::::::::::::::

## Introduction

VNC (Virtual Network Computing) is a graphical desktop-sharing system that uses the Remote Frame Buffer protocol to remotely control another computer. See [Wikipedia VNC][wikivnc]. This document uses [Ken Herner’s work][kensvnc].

For some, command line control of a personal computer and navigation of the file structure via a terminal emulator is natural, while others find it to be cumbersome.  For those who use modern windowing environments, say MacOS 26 (Tahoe), Windows 11, or the latest LTS version on Ubuntu, might prefer the WYSIWYG environments with mouse clicked drop-down menus and the like for their DUNE data analysis workflows.

As the High Performance Computing (HPC) environment is key for both interactive and batch processing of large cloud datasets, it only makes sense to utilize a windowing system, for example when developing analysis code, verification of data via CERN’s root software framework with analysis and histograms remotely displayed, knowing that ample horse power resides on the HPCs at Fermilab, and while you are instead comfortably home.

Virtual Network Computing (VNC) is a graphical desktop-sharing system that allows you to remotely control one computer (the server) from another device (the client/viewer) over a network. It transmits mouse and keyboard events from the client to the server and sends screen updates back, enabling full remote control. [[Reference]](https://discover.realvnc.com/what-is-vnc-remote-access-technology).

To pipe an entire windowing pane from a general purpose virtual machine (gvpm), for example dunegpvm14.fnal.gov, some hand shaking and configuration is needed. Here we outline the steps to configure and set up for remote analysis sessions. SSH Tunneling also could work.

The goal is to securely pipe an analysis session while on and using the HPC infrastructure at FNAL to your personal computer at home, for example. Running root for analysis of ntuple data is a good first test, where when logged on to a gpvm we broadcast homewards histogram plots. 

GNOME is a standard core graphical interface layer that manages windows, application launching, and notifications native to Linux operating systems. It is novel to control the gvpm globally interconnected system while sitting at your remote workspace, but managing the entire interface layer has proved overkill, and we suggest using the lighter weight system, [iceWM](https://en.wikipedia.org/wiki/IceWM).  

The iceWM is launched from the dunegpvm, and securely piped to your remote computer. There is no need to install iceWM on your personal computer, instead we extend it from the HPC and enjoy that FNAL manages the software; below, install notes seeded on [Ken Herner’s document][kensvnc].

Starting from your personal computer, we build a dunegpvm connector script in your .ssh directory located in your home directory. If needed, from your computer’s terminal:
```bash
macprompt$ mkdir .ssh 
macprompt$ cd .ssh
macprompt$ emacs -nw config-dunegpvmHH
```

![Seen above on an xterm window image](fig/dune-vnc-figs/dune-vnc-fig1.png)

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

![Seen above on an xterm window image](fig/dune-vnc-figs/dune-vnc-fig2.png)

Having this, connect to `dunegpvm14` using your version of the `config-dunegpvmHH`:

```bash
$ ssh -F ~/.ssh/config-dunegpvmHH dunegpvm14
```

![Seen above on an xterm window image](fig/dune-vnc-figs/dune-vnc-fig3.png)


Here is my session window when I source Dom’s `setupVNCNew.sh` to start the VNC.

![Seen above on an xterm window image](fig/dune-vnc-figs/dune-vnc-fig4.png)

Testing 




![The Carpentries!](https://raw.githubusercontent.com/carpentries/logo/master/Badge_Carpentries.svg){alt='Blue Carpentries hex person logo with no text.'}

[wikivnc]: https://en.wikipedia.org/wiki/VNC
[kensvnc]: https://wiki.dunescience.org/wiki/DUNE_Computing/Using_VNC_Connections_on_the_dunegpvms
