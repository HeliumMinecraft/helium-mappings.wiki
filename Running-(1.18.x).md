# How to Use


Add this to build.gradle

```gradle

plugins{

id 'net.enriquitomc.mods.sulfur' version 0.3.2

}

//Sulfur adds Forge's repository , Fabric's repository & My repository

dependencies{

//Optional. MCPConfig are not necessary
mappings 'de.oceanlabs.mcp:mcp_config:VERSION'

//You can use My patcher or MCPFixer
patcher 'net.enriquitomc.mods:patcher:1.2.38'

//Remapper varies depending on the mapping you use
remapper 'net.minecraftforge:ForgeAutoRenamingTool:0.1.17'

//You can use CFR, Procyon, ForgeFlower, etc...
decompiler 'net.fabricmc:cfr:0.9.3'

}





```

Before adding to build.gradle, add this to settings.gradle
```gradle

pluginManagement {
    repositories {
        maven {
            name = 'Enriquitomc'
            url = 'http://repositoryenriquitomc.sgvsh.ml/repo/'

        }
maven{

name= 'Vitra'
url = 'http://vitraproject.ml/maven2/'

}
        mavenCentral()
        gradlePluginPortal()
    }
}


```