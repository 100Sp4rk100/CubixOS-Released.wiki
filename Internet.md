# General Functioning of the Internet System

Here we will go over the presentation of the integrated internet system in CubixOS.

* [General Presentation](#General-presentation)  
* [Protocol](#Protocol)  
* [Encryption](#Encryption)  
* [Domain IP](#Domain-IP)  
* [Alternative IP](#Alternative-IP)  
* [Usage](#Usage)

***

## General Presentation  

The internet system allows computers to communicate. They can exchange files and data.  
This system is based on three main elements:  
* The `IP`, which identifies the computer on the network  
* The `protocol`, which defines a global internet network  
* The `encryption`, which secures communications  

Let's look at an image for better understanding:  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/InternetExampleCryptProtocolIP.png" alt="example" width=800>  

Here, we can see two rectangles: one red and one blue. They represent the protocols. The red one uses the `internet` protocol, while the blue one uses `example`. All computers within the same rectangle share the same protocol. As we can see, computers with different protocols cannot communicate with each other.  
We can also observe that not all computers have the same encryption. This means that computers with different encryption settings cannot communicate with each other.  
Each computer has its own IP address.  

***

## Protocol  

The protocol defines, as seen earlier, a set of computers. If you do not define it, it will have a default value: `internet`.  
If you change it, make sure to set it on all your relevant computers.  
In the settings, if you leave its field empty, it will take the default value.  

**Why change it?**  
It can be used to isolate your network from other players. Combined with [Encryption](#Encryption), it offers true security.  

***  

## Encryption  

Encryption allows your communications to be encrypted so that they can only be decoded by computers using the same key.  
It is defined as a key and has a default value. The default value is: `qegrfuyesqdjkqdbhusbvfcujqkloqudzogcvbsqhbfiuqezsch`.  
In the settings, if no key is set, it will default to this value.  
If you change it, make sure to define it on all your relevant computers.  

**Why change it?**  
It can be used to isolate your network from other players. Combined with [Protocol](#Protocol), it offers true security.  

***  

## Domain IP  

The domain IP is different. It allows defining a computer that will act as a relay between communications. You will then be able to set up a whitelist and a blacklist on the server side to filter IPs. More information [here](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Internet-Server-Instalation). This provides an additional layer of protection.  
It has no default value. Leave it empty if you do not need it. If you do need it, enter the IP of the relay server. This will assign you an IP in the format `SERVER_IP:NUM`, where `NUM` will always be between **100** and **999**.  

***  

## Alternative IP  

The alternative IP allows replacing a numeric IP with a text-based one. It must contain at least one `.`. You can set as many as you like. For this to work, a server must manage these alternative IPs. More information [here](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Internet-Server-Instalation).  
If you do not wish to use it, leave the field empty. Note that a static IP is required for this to function properly!  

***  

## Usage  

The definition order is important! It is structured as follows:  
`InternetProtocol:new(protocol, domainIp, crypt, altIP)`  

For more information, see [modules](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Modules).  
