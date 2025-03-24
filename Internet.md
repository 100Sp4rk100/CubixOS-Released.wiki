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

Le protocole définit, comme vue plus haut, un ensemble d'ordinateurs. Lorsque vous le définissez pas, il aura une valeur par défaut : `internet`.  
Si vous le changez, pensez à le définir sur tout vos ordinateurs concernés.  
Dans réglages sir vous laisser sa case vide, cela prendra la valeur par défaut.  

**Pourquoi le changer ?**  
Cela peut servir pour isoler votre réseau des autres joueurs. Couplé avec [Encryption](#Encryption), il offre une véritable sécurité.  

***

## Encryption  

***

## Domain IP  

***

## Alternative IP  

***

## Usage  

```InternetProtocol:new(protocol, domainIp, crypt, altIP)```