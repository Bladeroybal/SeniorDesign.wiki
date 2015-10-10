Requirements
---
When data is gathered from the Network Analyzer and saved on an Intel NUC, we need a reliable and automatic way to transfer the data from the NUC to the cloud server. Getting a basic file transfer done is the first step, and the next step would be making the process automatic.

FTP, SSH and SCP
---

After research, I found that SCP would most likely be our best option to meet these constraints. For the non-programmer, these terms might seem a bit confusing, so I'll go ahead and go over them first.

**FTP**

File Transfer Protocol, or FTP, is a standard network protocol used to transfer files over a TCP-based network (this includes the unsecured Internet) from one host to another. It uses a client-host architecture with a clear-text username and password, and is often considered the most basic of methods for transferring files. There are variations that are made to be more secure, but this is the general idea.

**SSH**

Secure Shell, or SSH, is an encrypted network protocol used to log in to another computer over an insecure network. What makes this my choice is that this method allows you to connect automatically without requiring a user to enter a username and password, provided you go through a few extra steps of initial setup.

**SCP**

Secure Copy Protocol, or SCP, is yet another protocol used to transfer files. The important difference (to us) between FTP and SCP is that the former _does not_ use SSH and the latter _does_. This means that we can set up this file transfer process to be automatic.

So, how do I do it?
---

**The Basics**

As stated at the beginning of this document, the first step is to get a barebones file transfer going from the NUC to the server. For now, I don't care about:
* How long it takes
* Where the file ends up on the server, as long as it gets there
* How much I have to manually specify in the transfer process

**Steps to Implement "The Basics"**

We are going to need to set up SSH in order to do use SCP. 