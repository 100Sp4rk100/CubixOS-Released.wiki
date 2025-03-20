# The different applications of the OS:  

* [Admin Check](#Admin-Check)
* [Explorer](#Explorer)
* [Image Viewer](#Image-Viewer)
* [Loading Screen](#Loading-Screen)
* [Settings](#Settings)
* [Popup](#Popup)
* [Screen Sharing](#Screen-Sharing)
* [Sound Player](#Sound-Player)
* [Text Viewer](#Text-Viewer)
* [Web](#Web)

## **Admin Check**  

Its main function is to verify if an action is indeed executed by the administrator.  

> `id : adminCheck`  
> No icon  
> No specific action upon voluntary opening  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("adminCheck", "adminCheck", {functionToExecuteIfSuccessful})`  


## **Explorer**  

It allows you to browse files and open them with the appropriate applications.  

> `id : fileExplorer`  

### General Usage  

Upon opening, you will be here:  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/FEdefault.png" alt="File Explorer os/Home" width=500>  

Here:  

* `<=` allows you to go back in the path  
* `Delete` deletes the selected file/folder  
* `Rename` renames the selected file/folder  
* `Move to` allows you to move the selected file/folder to another folder  
To go back in the path, use `..`. You can only go back one folder at a time. There is no limit when moving forward in the directory tree.  
* `Copy to` allows you to copy the selected file/folder to another folder  
To copy to a path that moves back in the directory tree, it works the same as `Move to`  
* `Name` allows you to create a file or folder  
To create a folder, do not include an extension. Folder names do not support `.` !  


To select a file or folder, right-click on it. Left-click allows you to open it.  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/FErightClic.png" alt="File Explorer os/Home]" width=500>  

An example of the `Applications` folder, which contains all the applications of the OS:  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/FEappFolder.png" alt="File Explorer os/Home]" width=500>


### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("fileExplorer", "fileExplorer", {optional path to open at launch (default : os/Home)})`


## **Image Viewer**  

It allows viewing and editing an image (.img).  

> `id : imageViewer`

### General Usage  

Upon opening, you will be here:

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/ImageVMain.png" width=500>  

Here, use `Open` to open an existing image.  
To create a new one, you need to make a new `.img` file and open it. Otherwise, you won't have the palette.  
Here is an example of a system image being opened:  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/ImageVIO.png" width=500> 

Here is an example of image creation and editing:  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/ImageVDrawing.png" width=500> 

**NOTE**:  
* You can use `a` to reload the image if it has been modified by a third-party program  
* During editing, the image is saved after each change  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("imageViewer", "imageViewer", {path of the image to open (optional)})`


## **Loading Screen**  

Cela permet de charger un écran partagé grâce à [Screen Sharing](#Screen-Sharing)  

> `id : loadingScreen`  

### General Usage  

Upon opening, you will be here:

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/loadingScreenMain.png" width=500>  

Ici :  
* `On screen`, si vous cliquez dessus affichera l'écran sur un moniteur positionné sur un des côtés de l'ordinateur
* `Load screen` lance le chargement de l'écran

**NOTE**:  
* Vous pouvez voir votre IP (`Your ip : XXXXXXXXX`). Elle est requise pour Screen Sharing  
* Une fois `Load screen` cliqué, vous ne pourrez plus rien faire tant que l'ordinateur n'aura pas reçu de signal de fin de la part de Screen Sharing (de l'autre ordinateur). Le seul moyen est de redémarrer l'ordinateur

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("loadingScreen", "loadingScreen", {pas d'arguments requis (laisser vide})`

## **Settings**



## **Popup**


## **Screen Sharing**


## **Sound Player**


## **Text Viewer**


## **Web**
