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