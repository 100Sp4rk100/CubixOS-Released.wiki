# The different applications of the OS:  

## **Admin Check**  

Its main function is to verify if an action is indeed executed by the administrator.  

> `id : adminCheck`  
> No icon  
> No specific action upon voluntary opening  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("adminCheck", "adminCheck", {functionToExecuteIfSuccessful})`  


## **Explorer**

Il permet de parcourir les fichiers et les ouvrir avec les bonnes applications.  

> `id : fileExplorer`  

### Usage général  

Lors de son ouverture vous vous retrouvez ici : 

<img scr="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/FEdefault.png" alt="File Explorer os/Home" width=500>  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("fileExplorer", "fileExplorer")`  
