# Les différents modules de l'os.  

Chaque module se trouve dans un dossier présent dans `os/`. Nous pouvons citer :  
* `Device Management`  
* `File System Management`  
* `Kernel`  
* `Libraries`  
* `Network Management`  
* `Process Management`  
* `Security Management`  
* `User Interface`  

## Device Management  
### `./Keyboard/`  

Ici, nous trouvons [keyboard.lua](https://github.com/100Sp4rk100/CubixOS-Released/blob/main/CubixOS/os/Device%20Management/Keyboard/keyboard.lua)  

Nous pouvons observer 2 fonctions :  

1. [getKeyboardCaractere](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/Device%20Management/Keyboard/keyboard.lua#L9)  

**`getKeyboardCaractere`** permet de retourner la touche du clavier cliquée. Notez que pour les touches suivantes, une chaine différentes est retourné :  
* `keys.enter` : `\n`  
* `keys.tab` : `\t`  
* `keys.backspace` : `%%`  

Au cas où l'évènement attendu n'es ni de type `key` ou `char`, alors la fonction retourne `§§§`.  

2. [getCorrespondanceKey](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/Device%20Management/Keyboard/keyboard.lua#L32)  

**`getCorrespondanceKey`** fonctionne comme `getKeyboardCaractere`, mais ne retournera que la touche correspondante qui possède une valeur spécial (comme expliquer dans le point du dessus). Si la correspondance est nul, cela retournera `§§§`. Le paramètre attendue doit être une clef.  

### `./Screen/`  

Ici, nous trouvons [Mouse Position.lua](https://github.com/100Sp4rk100/CubixOS-Released/blob/main/CubixOS/os/Device%20Management/Screen/Mouse%20Position.lua) et [Screen Event.lua](https://github.com/100Sp4rk100/CubixOS-Released/blob/main/CubixOS/os/Device%20Management/Screen/Screen%20Event.lua).  

Nous commencerons par `Mouse Position.lua` :  

Dans ce fichier il n'y a qu'une seule fonction : [detectMouse](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/Device%20Management/Screen/Mouse%20Position.lua#L1).  
L'objectif de `detectMouse` est de retourner la position de la souris lorsque l'utilisateur fait glisser la souris en cliquant. Il y a deux cas possibles : 
* l'évènement est de type `mouse_drag`. Alors la fonction vous retournera `true`, `x`, `y`  
* l'évènement n'est pas de type `mouse_drag`. Alors la fonction vous retournera `false`  

Voyons à présent `Screen Event.lua` :  

Dans ce fichier il y a deux fonctions :  

1. [detectScreenClics](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/Device%20Management/Screen/Screen%20Event.lua#L4)  
`detectScreenClics` permet de détecter les entrée utilisateurs.  

Si l'entrée est de type `mouse_click`, alors la fonction retournera :  
* `"clic"`  
* `x`  
* `y`  
* `mouse button`  

Si l'entrée est de type `char`, alors la fonction retournera :  
* `"key"`  
* `key selected`  

Sinon, la fonction retournera false.  

Notez que la fonction ne s'arrêtera seulement lors d'une action d'un utilisateur.  

2. [isClickInArea](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/Device%20Management/Screen/Screen%20Event.lua#L24)  

`isClickInArea` permet de savoir si un clic en `(clickX, clickY)` se trouve bien dans un rectangle `(x1, y1, x2, y2)`. La fonction renvoie donc `true` ou `false`.  

***

## File System Management  

***

## Kernel  

***

## Libraries  

***

## Network Management  

***

## Process Management  

***

## Security Management  

***

## User Interface  

***

# Les modules des différents serveurs.  

Ils sont tous très similaire à ceux de l'os.  