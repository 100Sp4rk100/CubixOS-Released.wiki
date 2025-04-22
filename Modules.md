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
Here we find [Data System Management.lua](https://github.com/100Sp4rk100/CubixOS-Released/blob/main/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua).  

We will find various functions for obtaining system information.  

1. [getSystemVar](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua#L9)  
This function retrieves a system variable stored in the encrypted file `os/OS Data/Var/SystemVar.sys`. The function only expects the name of the variable and will return its value if it exists or `nil` otherwise.  

Here are some examples of system variables:  
* `screencolor`  
* `static-ip`  
* `crypt-ip`  
* `protocol-ip`  
* `domain-ip`  
* `ALT-IP`  

2. [addSystemVar](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua#L31)  
This function allows adding a variable to the system, which will be encrypted and stored in the file `os/OS Data/Var/SystemVar.sys`. The function expects the name of the function and a value. Both should be in text form.  

3. [changeSystemVar](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua#L45)  
This function changes the value of a system variable. It is stored the same way as for the previous two functions. The arguments expected are the same as for `addSystemVar`.  

4. [getSystemData](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua#L72)  
System data of type `DATA` is slightly different from `VARIABLE`. Indeed, `DATA` is a file similar to the system data file, but it can contain several variables. All of it is encrypted with a chosen key.  

This function retrieves the contents of a data file at the path: `os/OS Data/Data/**dataName**.sys`. It expects the name of the data and the encryption key, both as text. An example of a key would be: `ezqguyfgerjfeshriogueshgiu`. The function returns a list of all variables in the form: `VAR_NAME=VALUE`.  

5. [addSystemData](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua#L87)  
This function adds a set of variables to the data. It expects the name of the data (text), the set of values (in the form `VAR_NAME=VALUE`, as a string) stored in a list, and the key (same format as for `getSystemData`).  

6. [changeSystemData](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua#L97)  
This function allows changing all the values stored in a data. You need to provide the name of the data, all the values, and the key.  

7. [getDataValue](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua#L110)  
This function works like `getSystemVar` but for specific data. It expects a set of data and the name of a variable stored in it. If found, the function returns its value; otherwise, `nil`.  

8. [getData](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua#L128)  
This function works like `getSystemData` but with a custom data storage path, and the file will not be encrypted.  

9. [addData](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua#L134)  
This function works like `addSystemData` but with a custom data storage path, and the file will not be encrypted.  

10. [changeData](https://github.com/100Sp4rk100/CubixOS-Released/blob/d1fc84464edcff39e1fc980928818b5139563d18/CubixOS/os/File%20System%20Management/Data%20System%20Management/Data%20System%20Management.lua#L144)  
This function works like `changeSystemData` but with a custom data storage path, and the file will not be encrypted.  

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