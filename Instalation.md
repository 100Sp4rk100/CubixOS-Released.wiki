# How to install CubixOS

Il faut savoir qu'il y aura 2 méthode :  
* La plus simple (mais la plus longue) : [1ère méthode](#La-méthode-la-plus-simple)
* La plus rapide (mais qui peut être plus complexe) : [2nd méthode](#La-méthode-la-plus-sûr)

## **La méthode la plus simple :**

1. Téléchargez les fichiers : 
> install-os.lua  
> SETUP.lua  
> os-compiled  

2. Les importer sur un ordinateur avancé
> Prenez les fichiers et faite glisser jusque dans la case de l'ordinateur (dans le jeu)  

3. Exécutez `install-os.lua` puis `SETUP.lua`  

4. Pour libérer de l'espace (OPTIONEL) :  
`rm os-compiled`  
`rm SETUP.lua`  
`rm install-os.lua`  

5. Enfin, redémarrez l'ordinateur

En cas d'erreur lors de l'étape 3:
> réessayer  
> En cas de récidive passer a la [2nd méthode](#La-méthode-la-plus-sûr)


## **La méthode la plus sûr :**
1. Téléchargez le dossier `os` :  
L'importer dans l'ordinateur avancé

2. Téléchargez le fichier : 
> SETUP.lua  

3. Déplacez le fichier `os/startup.lua` à la racine

4. Exécutez `SETUP.lua`

5. Pour libérer de l'espace (OPTIONEL) :  
`rm SETUP.lua`  

6. Enfin, redémarrez l'ordinateur