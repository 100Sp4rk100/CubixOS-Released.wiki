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

***

## **Admin Check**  

Its main function is to verify if an action is indeed executed by the administrator.  

> `id : adminCheck`  
> No icon  
> No specific action upon voluntary opening  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/adminCheckMain.png" width=500>  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("adminCheck", "adminCheck", {functionToExecuteIfSuccessful})`  

***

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

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/FErightClic.png" width=500>  

An example of the `Applications` folder, which contains all the applications of the OS:  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/FEappFolder.png" alt="File Explorer os/Home]" width=500>


### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("fileExplorer", "fileExplorer", {optional path to open at launch (default : os/Home)})`

***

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
* You can open the file directly from the explorer without going through `Open`  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("imageViewer", "imageViewer", {path of the image to open (optional)})`

***

## **Loading Screen**  

This allows loading a shared screen using [Screen Sharing](#Screen-Sharing).  

> `id : loadingScreen`  

### General Usage  

Upon opening, you will be here:

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/loadingScreenMain.png" width=500>  

Here:  
* `On screen` – If you click on this, it will display the screen on a monitor positioned on one of the sides of the computer.  
* `Load screen` starts loading the screen.  

**NOTE**:  
* You can see your IP (`Your IP: XXXXXXXXX`). This is required for Screen Sharing  
* Once `Load screen` is clicked, you won't be able to do anything until the computer receives an end-of-exchange signal from Screen Sharing (from the other computer). The only way out is to restart the computer  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("loadingScreen", "loadingScreen", {no required arguments (leave empty)})`

***

## **Settings**  

This allows managing the computer: rebooting it, regenerating encryption keys, switching the IP from static to non-static, and configuring the IP.

> `id : osSettings`

### General Usage

Upon opening, you will be here:

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/osSettingsMain.png" width=500>  

Here:  
* `Regenerate Security Keys` regenerates the keys that encrypt your passwords/system data. This is necessary if you suspect a data breach.  
* `Reboot` restarts the computer.  
* `Ip Static` sets the IP as static. This means that at each reboot, it will remain the same. This is mandatory when using a domain name (`alt IP`).  
* `Domain IP` should be filled in **ONLY** when you want this device to be managed.  
* `Protocol` allows changing the internet protocol. It is not recommended to modify it.  
* `Crypt` allows changing the internet encryption. It is not recommended to modify it.  
* `Alt IP` allows defining a domain name.  

**NOTE**:  
* `Domain IP`, `Protocol`, `Crypt`, and `Alt IP` should be filled together if you use multiple parameters. For example, if you want both a `Domain IP` and an `Alt IP`, you need to fill in both fields. `Protocol` and `Crypt` have default values.  
* More information on `Domain IP`, `Protocol`, `Crypt`, and `Alt IP` can be found in the [Internet](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Internet) section.  
* You can see your IP (`Your IP: XXXXXXXXX`).  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("osSettings", "osSettings", {no required arguments (leave empty)})`

***

## **Popup**

Its main function is to show a popup with a custom message to give an information  

> `id : popup`  
> No icon  
> No specific action upon voluntary opening  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/popupMain.png" width=500>  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("popup", "popup", {message, custom sound path (optional)})`  

***

## **Screen Sharing**

This allows sharing your screen with a person using [Loading Screen](#Loading-Screen).

> `id : screensharing`

### General Usage

Upon opening, you will be here:

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/screensharingBase.png" width=500>  

Here:  
* `Sharing screen` starts or stops the screen sharing.  
* `Set` defines the target IP (the `Your IP` part from `Loading Screen`).  

Here are two examples with different target IPs:  

* With a standard IP:  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/screensharingEx1.png" width=500>  

* With a managed IP:  

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/screensharingEx2.png" width=500>  

**NOTE**:  
* You cannot share your home screen.  
* You can see your IP (`Your IP: XXXXXXXXX`).  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("screensharing", "screensharing", {no required arguments (leave empty)})`

***

## **Sound Player**

This application allows you to play audio files (in `.dfpwm`).

> `id : soundPlayer`

### General Usage

Upon opening, you will be here:

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/soundPlayerBase.png" width=500>  

Here:  
* `Play/Stop` allows you to start or stop the audio (stopping may take some time).  
* `Open` lets you open an audio file.  

**NOTE**:  
* You can open the file directly from the explorer without going through `Open`.  
* You can see your file directory.  

### How to get an audio file in `.dfpwm`?

Use this [website](https://music.madefor.cc/) to convert your file.  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("soundPlayer", "soundPlayer", {directory of file to open (optional)})`  

***

## **Text Viewer**

This application allows you to read all text files (dat, txt, inf, ...).

> `id : textViewer`

### General Usage

Upon opening, you will be here:

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/textViewerBase.png" width=500>  

Here:  
* `Open` allows you to open a file.  
* The purple arrows allow you to move left and right (like the horizontal scroll bar in a real text editor).  
* The blue arrows allow you to move up and down (like the vertical scroll bar in a real text editor).  

**NOTE**:  
* You can open the file directly from the explorer without going through `Open`.  
* You can see your file directory.  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("textViewer", "textViewer", {directory of file to open (optional)})`  

***

## **Web**

This application allows you to load websites hosted on other computers (see the [internet](https://github.com/100Sp4rk100/CubixOS-Released/wiki/Internet) section).

> `id : web`

### General Usage

Upon opening, you will be here:

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/webBase.png" width=500>  

Here:  
* `Search bar` is the text field where you enter the IP and the site to open.  
* `Search` launches the search.  

**NOTE**:  
* You can see your IP (`Your IP: XXXXXXXXX`).  

### What should be entered in the Search bar?  

Simply:  
* The IP address.  
* The site name.  
* The site file.  

All separated by `/`.  

**NOTE**:  
* The IP can be a standard, managed, or alt-IP type (426752156, 428434521:402, example.web1).  
* The site name corresponds to the folder in `host` (on the server side).  
* The file name should not include `.wb`.  
* The site name represents the file path, so it can contain `/`.  
  For example: `426752156/exampleSite/website1/page3/index`.  
  Here:  
  * `426752156` is the IP address.  
  * `exampleSite/website1/page3` is the file path (the site name).  
  * `index` is the file name.  

Here is an example image:

<img src="https://github.com/100Sp4rk100/CubixOS-Released/blob/main/Images/webEx.png" width=500>  

### Called by another program  

> `dofile("os/Process Management/launchApplication.lua")`  
> `runApplication("web", "web", {no required arguments (leave empty)})`  
