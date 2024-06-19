# Created Metasploitable Dev Page

---

The guide for Metasploitable 2 can be found [here](https://github.com/edurange/edurange-flask/blob/master/edurange_refactored/templates/tutorials/Metasploitable/Metasploitable.md).

---

## What remains to be done:

### Metasploitable 2:

Very little work is still needed for Metasploitable 2. The scenario and the guide should be ready for use. However, both would likely benefit from revision in the future, perhaps after being tested on students.

### Metasploitable 3:

Metasploitable 3 still needs a lot of work. The scenario is currently only a container on docker hub, edurange is still lacking the files to create this scenario so it can be used.
A guide must also be written to inform players what to do in the scenario.

---

## predrafted steps and questions
### Learning objectives: students will be able to
   - scan a target to find vulnerabilities
   - use the metasploit console to evaluate vulerabilities
   - use the metasploit console to exploit vulnerabilities
### steps:
   - find the vulnerabilities
      - give them a target to scan
      - get the student to recognize which ports are vulnerable and which are not?

   - exploit vulnerabilities using metasploit
      - msfconsole
      - help
      - search [vuln]
      - use [exploit path]
      - options
      - set [option] [value]
      - exploit
      - back

   - learn how the vulnerabilities can be removed (?)


### questions:
   - how do we let students know which ports / services to try and exploit and which to ignore?
   - mh.splt sometimes has multiple exploits for certain services, how do we guide students to the intended exploit? 
   - should we guide students to one exploit for a service or should we expand the exercise to use all exploits for a given service?
   - how does one learn which exploits are which in the first place?

---

### suggested nmap scans

SERVICE/VERSION DETECTION:
  `-sV`: Probe open ports to determine service/version info
  `--version-intensity <level>`: Set from 0 (light) to 9 (try all probes)


`--version-trace` (Trace version scan activity)
           This causes Nmap to print out extensive debugging info about what
           version scanning is doing. It is a subset of what you get with
           `--packet-trace`.


`--version-intensity` intensity (Set version scan intensity)
           When performing a version scan (`-sV`), Nmap sends a series of
           probes, each of which is assigned a rarity value between one and
           nine. The lower-numbered probes are effective against a wide
           variety of common services, while the higher-numbered ones are
           rarely useful. The intensity level specifies which probes should
           be applied. The higher the number, the more likely it is the

---
### potential walkthrough guides for reference:
https://www.hackingarticles.in/comprehensive-guide-on-metasploitable-2/

https://metaspolitable2.wordpress.com/2017/10/06/first-blog-post/

https://matrixlabsblog.wordpress.com/2019/04/02/metasploitable-2-full-walkthrough/

https://bluestarcyber.com/metasploitable-two-my-walkthrough/

---
---

### Metasploitable 2 Services

| Port  | Service      | Identity            | Path                       | Command       |
|-------|--------------|---------------------|----------------------------|---------------|
|   21  | ftp          | vsftpd              | /etc/init.d/xinetd         | [path] start  |
|   22  | ssh          |                     | /etc/init.d/ssh            | [path] start  |
|   23  | telnet       |                     | /etc/init.d/xinetd         | [path] start  |
|   25  | smtp         |                     | [path not used]            | postfix start |
|   80  | http         | apache              | /etc/init.d/apache2        | [path] start  |
|  139  | netbios-ssn  | samba               | /etc/init.d/samba          | [path] start  |
|  445  | microsoft-ds | samba               | /etc/init.d/samba          | [path] start  |
|  512  | exec         | r services          | /etc/init.d/xinetd         | [path] start  |
|  513  | login        | r services          | /etc/init.d/xinetd         | [path] start  |
|  514  | shell        | r services          | /etc/init.d/xinetd         | [path] start  |
| 1524  | ingreslock   |                     | /etc/init.d/xinetd         | [path] start  |
| 3306  | mysql        |                     | /etc/init.d/mysql          | [path] start  |
| 3632  | distccd      |                     | /etc/init.d/distcc         | [path] start  |
| 5432  | postgresql   |                     | /etc/init.d/postgresql-8.3 | [path] start  |
| 6667  | irc          | unrealircd          | /etc/unreal/unreal         | [path] start  |

Problem Services:

| Port  | Service     | Identity               | Problem                                                |
|-------|-------------|------------------------|--------------------------------------------------------|
|    53 | domain      | dns                    | could not be found or identified in file system        |
|   111 | rpcbind     |                        | could not be found or identified in file system        |
|  1099 | rmiregistry |                        | maybe found, but error received when "started"         |
|  2049 | nfs         | network file system    | maybe found, but error received when "started"         |
|  2121 | ccproxy-ftp | ccproxy ftp server?    | could not be found or identified in file system        |
|  5900 | vnc         |                        | possibly in 2 locations, received error when "started" |
|  6000 | X11         |                        | maybe found, but no response when "started"            |
|  6697 | unknown     | irc via ssl?           | unknown service, may be irc via ssl, nothing yet found |
|  8009 | ajp13       | apache jserv protocol? | could not be found or identified in file system        |
|  8180 | unknown     |                        | unknown service                                        |
|  8787 | unknown     | message server?        | unknown service, may be a message server?              |
| 39292 | unknown     |                        | unknown service                                        |
| 43729 | unknown     |                        | unknown service                                        |
| 44813 | unknown     |                        | unknown service                                        |
| 55852 | unknown     |                        | unknown service                                        |

---

### Metasploitable 3 Services

| Port | Service     | Identity              | Path        |
|------|-------------|-----------------------|-------------|
|   21 | ftp         | proftpd               | /etc/init.d |
|   22 | ssh         | openssh               | /etc/init.d |
|   80 | http        | apache 2              | /etc/init.d |
|   80 | http ?      | drupal                |             |
|   80 | http ?      | phpmyadmin            |             |
|  445 | netbios-ssn | samba                 | /etc/init.d |
|  631 | ipp         | cups                  | /etc/init.d |
| 3000 | ppp         | user-level ppp daemon | /etc/init.d |
| 3306 | mysql       | mysql                 | /etc/init.d |
| 3500 | http        | webrick               |             |
| 6697 | irc         | unrealircd            | /etc/init.d |
| 8080 | http ?      | apache continuum      |             |
| 8181 | http        | webrick               |             |

#### Possible Service Paths:

- Drupal:
    - /var/www/html/drupal
    - /var/lib/mysql-default/drupal

- phpMyAdmin:
    - /var/www/html/phpmyadmin
    - /usr/local/php
    - /usr/local/lib/php
    - /usr/local/include/php
    - /usr/local/bin/php
    - /var/www/html/drupal/modules/php

- WEBrick:
    - /usr/lib/ruby/1.9.1/webrick
    - /usr/lib/ruby/2.3.0/webrick
    - /opt/chef/embedded/lib/ruby/2.4.0/webrick

- Apache Continuum:
    - /etc/init.d
    - /opt/apache_continuum/apache-continuum-1.4.2/bin/continuum

---
