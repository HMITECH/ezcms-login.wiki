**1) In cpanel run terminal: ( or ssh using any agent)**

seno@sofiya ~]$ pwd

/home/seno

[seno@sofiya ~]$ cd dev.soilsens.com/

[seno@sofiya dev.soilsens.com]$ git clone https://github.com/HMITECH/ezcms-login.git

Cloning into 'ezcms-login'...

remote: Enumerating objects: 29, done.

remote: Counting objects: 100% (29/29), done.

remote: Compressing objects: 100% (27/27), done.

remote: Total 1644 (delta 2), reused 16 (delta 0), pack-reused 1615

Receiving objects: 100% (1644/1644), 2.83 MiB | 4.95 MiB/s, done.

Resolving deltas: 100% (353/353), done.

**2) Rename the ezcms-login folder for added security (optional)**
$ mv ezcms-login login

**3) Copy everything from root_files to website root**
cp -r ezcms-login/root_files/* ./

**4) Edit config.php in the web root folder and enter your database credentials.**
Set use redis to false to start with and enable if you have redis db0 free later
$nano config.php

**5) Import the database sql file (use the latest version)**
Currently it is ezcms.5.5.sql
$ mysql  -useno -p'password' seno_sitedb < ezcms-login/_sql/ ezcms.5.5.sql

