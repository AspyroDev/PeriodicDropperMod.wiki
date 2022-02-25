# Documentation à apporter et mettre en page  

- Installation d'un JDK approprié à la version Minecraft dans laquelle on veut créer le mod
- Téléchargement d'une version de Forge adaptée à la version Minecraft dans laquelle on veut créer le mod
- Premiers paramètres à modifier avant d'attaquer le code du mod
  - Dans le fichier *build.gradle* :
    - La version du mod : `<MinecraftVersion>-<ModVersion>` par convention
    - Le nom du package (group) : `<GroupPackageName>.<ModPackageName>`. "ModPackageName" et "modid" sont la même chose dans ce contexte-ci.
    - Le nom de l'archive (achivesBaseName) : `<ModPackageName>`
    - Toutes les apparitions de `examplemod` par `<ModPackageName>`
    - Les mappings utilisés