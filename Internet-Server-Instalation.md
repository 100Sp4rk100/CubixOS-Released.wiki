# Explanation of the installation of the different possible servers.  
There are 3 servers:  
* The [server for alt-ip](#SETUP-Alt-IP-server)  
* The [server for domain management](#SETUP-Domain-Gestion-server)  
* The [web server](#SETUP-Web-server)  

**Keep in mind that you can also import the respective server folders instead of using the compiled file!**  
This will work the same way as installing the OS. In that case, do not forget `SETUP.lua` and `startup.lua`.  

**Note that there may still be bugs if you combine the functions of different servers together. I am working on fixing them. Everything should work fine between [server for alt-ip](#SETUP-Alt-IP-server) and [web server](#SETUP-Web-server).**  

## SETUP [Alt-IP](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Internet#Alternative-IP) server  

First, download the following files [here](https://github.com/100Sp4rk100/CubixOS-Released/tree/main/alt-ip%20server):  
> `SETUP.lua`  
> `server-compiled`  
> `startup.lua`  

Also download `decompiler.lua` [here](https://github.com/100Sp4rk100/CubixOS-Released/tree/main/useful%20resources)  

Import the 4 files into the computer the same way as [here](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Instalation)  

* Run `decompiler.lua` and enter `server-compiled` when prompted.  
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

First, download the following files [here](https://github.com/100Sp4rk100/CubixOS-Released/tree/main/Domain%20Server):  
> `SETUP.lua`  
> `server-compiled`  
> `startup.lua`  
> `regenerateIP.lua`  

Also download `decompiler.lua` [here](https://github.com/100Sp4rk100/CubixOS-Released/tree/main/useful%20resources)  

Import the 5 files into the computer the same way as [here](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Instalation)  

* Run `decompiler.lua` and enter `server-compiled` when prompted.  
* Wait for it to notify you when the decompilation is complete.  
* Run `SETUP.lua`  
* You can delete `SETUP.lua`, `server-compiled`, `regenerateIP.lua`, and `decompiler.lua`.  
* Restart your computer  
* And that's it!  

**How to configure the server and add alt-ips?**  

Go to `server/config` and you will find `config.dat`, `blacklist.dat`, `whitelist.dat` and `devices.dat`.  

1. In `config.dat` you can set the protocol to use and encryption.  
Both are optional, but if you want to change, add this to `config.dat`:  

```
protocol=example
crypt=ztfdzehygvfhq
```  

Only put the element you want to change. You can of course change `example` or `ztfdzehygvfhq` to other values.

2. In `devices.dat` to add a devices to the domain, add `NUM` each time in the file.  
You can find `NUM` on the client IP : `DOMAIN_IP:NUM`
You can define as many as you want (but only one per line!). For example:  

```
452
123
456
455
963
```  

3. In `blacklist.dat`, you can list the IPs or alt-IPs that you want to prevent managed clients from accessing.  
Keep in mind that if the IPs you want to block are not static, this will not work properly! It is best to prioritize alt-IPs.  

You can add as many IPs/alt-IPs as you want, but only one per line! For example:  

```
425103854
846467456
tuto.example
hello.world
874515121
```

4. `whitelist.dat` works exactly like `blacklist.dat`, but it allows restricting connections to clients only to the IPs/alt-IPs defined in `whitelist.dat`. Similarly, external computers will only be able to communicate if their IP/alt-IP is defined in `whitelist.dat`.  

Each time a parameter is changed, whether in `config.dat`,  `devices.dat`, `blacklist.dat` or `whitelist.dat` the server will need to be restarted after each change. 

**`regenerateIP.lua`** is useful for regenerating the server's IP. Keep in mind that you will then need to change the domain IP on each client!  

**Note:**  
For more convenience, when configuring the client, consider setting its IP to static so that you don’t have to configure it on the server at each client startup!  

***

## SETUP Web server  

First, download the following files [here](https://github.com/100Sp4rk100/CubixOS-Released/tree/main/WebServer):  
> `SETUP.lua`  
> `server-compiled`  
> `host-compiled`
> `startup.lua`  
> `regenerateIP.lua`  

Also download `decompiler.lua` [here](https://github.com/100Sp4rk100/CubixOS-Released/tree/main/useful%20resources)  

Import the 6 files into the computer the same way as [here](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Instalation)  

* Run `decompiler.lua` and enter `server-compiled` when prompted.  
* Wait for it to notify you when the decompilation is complete.  
* Run `decompiler.lua` and enter `host-compiled` when prompted.  
* Wait for it to notify you when the decompilation is complete.  
* Run `SETUP.lua`  
* You can delete `SETUP.lua`, `server-compiled`, `regenerateIP.lua`, `host-compiled` and `decompiler.lua`.  
* Restart your computer  
* And that's it!  

**`regenerateIP.lua`** is useful for regenerating the server's IP. Keep in mind that you will then need to change the domain IP on each client!  

1. You don't have to worry about the `server` folder unless you want to add files/variables accessible to everyone.  
To do this, go to `server/$file$` or `server/$var$`.  
In `server/$file$`, add your files.  
In `server/$var$`, add your variables in a file named `var.dat`. Variables must be in the format `NAME=VALUE`, as in the following example:

```
example=hello world !
tuto=internet
```

**There must be no spaces between `=` and `NAME`/`VALUE`.**  

2. The `host` folder is where your websites will be hosted. For each site, you need to create a folder. Inside, you can add as many subfolders or files as you want. The files used to display the site must have the `.wb` extension.  
Keep in mind that all your files can be downloaded.  
To learn how to load a site, refer to the corresponding [Web Application](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Applications#web) section. You can test with the example site provided in `server/host`.  

To understand how to access variables or files from a site or the server, refer to the [Tutorials](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Tutorials) category in the wiki.
