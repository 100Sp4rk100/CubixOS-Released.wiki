# Explanation of the installation of the different possible servers.  
There are 3 servers:  
* The [server for alt-ip](#SETUP-Alt-IP-server)  
* The [server for domain management](#SETUP-Domain-Gestion-server)  
* The [web server](#SETUP-Web-server)  

## SETUP [Alt-IP](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Internet#Alternative-IP) server  

First, download the following files [here](https://github.com/100Sp4rk100/CubixOS-Released/tree/main/alt-ip%20server):  
> `SETUP.lua`  
> `server-compiled`  
> `startup.lua`  

Also download `decompiler.lua` [here](https://github.com/100Sp4rk100/CubixOS-Released/tree/main/useful%20resources)  

Import the 4 files into the computer the same way as [here](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Instalation)  

* Run `decompiler.lua` and enter server-compiled when prompted.  
* Wait for it to notify you when the decompilation is complete.  
* Run `SETUP.lua`  
* You can delete `SETUP.lua`, `server-compiled`, and `decompiler.lua`.  
* Restart your computer  
* And that's it!  

**How to configure the server and add alt-ips?**  

Go to `server/config` and you will find `config.dat` and `domain.dat`.  

1. In `config.dat` you can set the protocol to use and encryption.  
Both are optional, but if you want to change, add this to `config.dat`:  

```
protocol=example
crypt=ztfdzehygvfhq
```  

Only put the element you want to change. You can of course change `example` or `ztfdzehygvfhq` to other values.

2. In `domain.dat` to add an alt-ip, add `IP=alt-ip` each time in the file.  
You can define as many as you want (but only one per line!). For example:  

```
423285631=example.IPclassic.1
235752103=example.IPclassic.2
364201320:852=example.IPdomain.1
913264512:413=example.IPdomain.2
853135455=example.2
```  

Each time a parameter is changed, whether in `config.dat` or `domain.dat`, the server will need to be restarted after each change. 

***

## SETUP [Domain Gestion](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Internet#Domain-IP) server  

***

## SETUP Web server  