# Explicaction de l'instalation des différents serveur possibles.  
Il y a 3 serveurs :  
* Le [serveur pour les alt-ip](#SETUP-Alt-IP-server)  
* le [serveur pour la gestion de domaine](#SETUP-Domain-Gestion-server)  
* le [serveur web](#SETUP-Web-server)  

## SETUP [Alt-IP](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Internet#Alternative-IP) server  

Tout d'abord, il faut télécharger les fichiers suivant [ici](https://github.com/100Sp4rk100/CubixOS-Released/tree/main/alt-ip%20server) :  
> `SETUP.lua`  
> `server-compiled`  
> `startup.lua`  

Téléchargez aussi `decompiler.lua` [ici](https://github.com/100Sp4rk100/CubixOS-Released/tree/main/useful%20resources)  

Importez les 4 fichiers dans l'ordinateur de la même façon qu'[ici](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Instalation)  

* Lancez `decompiler.lua` et entrez `server-compiled` lorsqu'il vous le demande.  
* Attendez qu'il vous signal la fin de la décompilation.  
* Lancez `SETUP.lua`  
* Vous pouvez supprimer `SETUP.lua`, `server-compiled`, et `decompiler.lua`.  
* Redémarez votre ordinateur  
* Et voilà !  

**Comment configurer le serveur et ajouter des alt-ip ?**  

Rendez vous dans `server/config` et vous trouverez `config.dat` et `domain.dat`.  

1. Dans `config.dat` vous pouvez définir le protocole à utiliser et le cryptage.  
Les deux sont optionnels, mais si vous voulez changer ajouter cela dans `config.dat` :  

```lua
protocol=example
crypt=ztfdzehygvfhq
```

***

## SETUP [Domain Gestion](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Internet#Domain-IP) server  

***

## SETUP Web server  