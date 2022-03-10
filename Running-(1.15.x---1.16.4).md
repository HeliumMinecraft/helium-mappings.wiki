Add this to settings.gradle

```gradle
pluginManagement{

repositories{

maven{

name "EnriquitoMC"
url "http://repositoryenriquitomc.sgvsh.ml/repo/"

}

mavenCentral()
gradlePluginPortal()
}

}







```

After adding to settings.gradle, add this to build.gradle
```gradle

plugins{

id 'net.enriquitomc.mods.sulfur' version 0.2.3


}

dependencies{


//Replace VERSION for MCP's version
mappings 'de.oceanlabs.mcp:mcp_config:VERSION'

remapper 'net.minecraftforge:ForgeAutoRenamingTool:0.1.17'
decompiler 'net.fabricmc:cfr:0.9.3'
patcher 'MCPFixer:MCPFixer:0.0.1-SNAPSHOT'

}

```