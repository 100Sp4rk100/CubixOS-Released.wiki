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



### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("fileExplorer", "fileExplorer")`  
