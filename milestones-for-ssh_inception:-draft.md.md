# ssh inception

## prerequisite background

- Basic networking concepts
- Getting Started
- Using `ssh`
- Finding files using `grep`, `find`, `locate`

## Guide


### Learning Objectives to be turned into milestones. 
- can find their IP address
- can use `ssh` with non-default ports
- can use `ssh` with RSA keys
- can translate CIDR notation into a range of addresses
- use `grep` to find a file based on content
- use find to find a file based on filename and file type
- use `ftp` to get a file
- exploit a weakness in `ftp`
- use a key to decrypt a file
- translate between base64 and ASCII
- use `ssh` to execute a command without creating a shell


### questions
what is a network?

How do you find your IP address?

what is a subnetwork?

How do you find your network and gateway?

How do messages actually get to their destinations?

what is a local area network (LAN)?
 any node you can get to without going through a router. 

what are the OSI and Internet protocol stacks?
The link layer handles traffic on the LAN.

What are local IP addresses?
There are certain IP addresses that are local to a LAN, and therefore cannot be routed outside of the LAN.
In IPv4 these are the possibilities:

- 10.*.*.*
- 192.168.*.*
- 172.*.*.*

What is CIDR notation?

How do you find out what your LAN is?

what tool do you use to scan a network?

What protocols can you use to scan a network?

Why would you not want your network to be scanned?

What is a firewall?
note: maybe we should block all ip addresses except one.

Can you have a network that doesn't have a router?

### milestones
- nmap 10.OCTET.0.0/24
- ssh -p123 10.OCTET.0.7 
- ssh -i id_rsa 10.OCTET.0.10
- ssh 10.OCTET.0.13
- ftp 10.OCTET.0.14
- ssh 10.OCTET.0.16
- ssh 10.OCTET.0.17




### special topics: 
- NAT 

- port forwarding

