# The different OS modules.

Each module is located in a folder inside `os/`. We can list:  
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

Here we find [keyboard.lua](https://github.com/100Sp4rk100/CubixOS-Released/blob/main/CubixOS/os/Device%20Management/Keyboard/keyboard.lua)  

We can observe 2 functions:  

1. [getKeyboardCaractere](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/Device%20Management/Keyboard/keyboard.lua#L9)  

**`getKeyboardCaractere`** returns the key that was pressed. Note that for the following keys, a different string is returned:  
* `keys.enter` : `\n`  
* `keys.tab` : `\t`  
* `keys.backspace` : `%%`  

If the expected event is neither of type `key` nor `char`, the function returns `§§§`.  

2. [getCorrespondanceKey](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/Device%20Management/Keyboard/keyboard.lua#L32)  

**`getCorrespondanceKey`** works like `getKeyboardCaractere`, but only returns the key that has a special value (as explained above). If there is no match, it returns `§§§`. The expected parameter must be a key.  

### `./Screen/`  

Here we find [Mouse Position.lua](https://github.com/100Sp4rk100/CubixOS-Released/blob/main/CubixOS/os/Device%20Management/Screen/Mouse%20Position.lua) and [Screen Event.lua](https://github.com/100Sp4rk100/CubixOS-Released/blob/main/CubixOS/os/Device%20Management/Screen/Screen%20Event.lua).  

Let's start with `Mouse Position.lua`:  

This file has only one function: [detectMouse](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/Device%20Management/Screen/Mouse%20Position.lua#L1).  
The purpose of `detectMouse` is to return the mouse position when the user drags the mouse while clicking. There are two possible cases:  
* the event is of type `mouse_drag`. Then the function will return `true`, `x`, `y`  
* the event is not of type `mouse_drag`. Then the function will return `false`  

Now let's look at `Screen Event.lua`:  

This file contains two functions:  

1. [detectScreenClics](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/Device%20Management/Screen/Screen%20Event.lua#L4)  
`detectScreenClics` is used to detect user inputs.  

If the input is of type `mouse_click`, the function will return:  
* `"clic"`  
* `x`  
* `y`  
* `mouse button`  

If the input is of type `char`, the function will return:  
* `"key"`  
* `key selected`  

Otherwise, the function will return false.  

Note that the function will only stop upon a user's action.  

2. [isClickInArea](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/Device%20Management/Screen/Screen%20Event.lua#L24)  

`isClickInArea` checks whether a click at `(clickX, clickY)` is within a rectangle `(x1, y1, x2, y2)`. The function returns either `true` or `false`.  

***

## File System Management  
### ./Data System Management  
Ici nous trouvons [Data System Management.lua](https://github.com/100Sp4rk100/CubixOS-Released/blob/main/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua).  

Nous allons trouver diverse fonction permettant d'obtenir des informations système.  

1. `getSystemVar`  
Cette fonction va récupérer une variable système stocker dans le fichier crypté `os/OS Data/Var/SystemVar.sys`. La fonction attend seulement le nom de la variable et vous retournera sa valeur si elle existe ou alors `nil`, le cas échéant.  

Voici des exemple de variable système :  
* `screencolor`  
* `static-ip`  
* `crypt-ip`  
* `protocol-ip`  
* `domain-ip`  
* `ALT-IP`  

2. [addSystemVar]()  
Cette fonction permet d'ajouter une variable au système, qui sera crypté et stocker dans le fichier `os/OS Data/Var/SystemVar.sys`. La fonction attend le nom de la fonction ainsi qu'une valeur. Les deux sous forme de texte.  

3. [changeSystemVar]()  
Cette fonction permet de changer la valeur d'une variable système. Elle se trouve stocker de la même façon que pour les 2 fonctions précédentes. Les arguments attendus sont les même que pour `addSystemVar`.  

4. [getSystemData]()  
Les données système de type `DATA` ont un peu différentes de celle de type `VARIABLE`. En effet, les `DATA` sont un fichier identique a celui des données système pouvant contenir plusieurs variables. Le tout cryptés avec une clef choisi.  

Cette fonction permet d'obtenir le contenue d'un fichier data a l'adresse : `os/OS Data/Data/**dataName**.sys`. Cette fonction attend le nom de la data ainsi que la clef de chiffrement. Les deux sous forme de texte. Un exemple de clef serai : `ezqguyfgerjfeshriogueshgiu`. La fonction retournera une liste de toute les variable sous la forme : `VAR_NAME=VALUE`.  

5. [addSystemData]()  
Cette fonction permet d'ajouter un ensemble de variable aux data. La fonction attend donc le nom de la data, sous forme de texte, l'ensemble de valeurs (de la forme `VAR_NAME=VALUE`, en chaine de caractère) stockées dans une liste ainsi que la clef (de même forme que pour `getSystemData`).  

6. [changeSystemData]()  
Cette fonction permet de changer toutes les valeurs stocker dans une data. Il faut donc fournir le nom de la data, toutes les valeurs et la clefs.  

7. [getDataValue]()  
Cette fonction fonctionne comme `getSystemVar` mais avec des data données. La fonction attend donc un ensemble de data et le nom d'une variable stocker dedans. Si elle est trouvée, la fonction retournera sa valeur. Le cas échéant, `nil`. 

8. [getData]()  
Cette fonction fonctionne comme `getSystemData` mais avec un chemin de stockage de données personnalisée et le fichier ne sera pas crypté.  

9. [addData]()  
Cette fonction fonctionne comme `addSystemData` mais avec un chemin de stockage de données personnalisée et le fichier ne sera pas crypté.  

10. [changeData]()  
Cette fonction fonctionne comme `changeSystemData` mais avec un chemin de stockage de données personnalisée et le fichier ne sera pas crypté.  

### ./File Gestion  

### ./Folder Gestion  

### ./Global  

### ./List  

### ./String Gestion  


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

# The modules of the different servers.  

They are all very similar to those of the OS.  