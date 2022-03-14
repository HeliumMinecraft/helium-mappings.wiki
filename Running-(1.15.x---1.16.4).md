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
//In this case is Osmium because i made osmium from 1.15 to 1.16.4
id 'Osmium' version 0.1.2


}

dependencies{


//Replace VERSION for MCP's version
mappings 'de.oceanlabs.mcp:mcp_config:VERSION'

//If you use Mappings & Patcher, Remapper & Decompiler adds in automatic
patcher 'MCPFixer:MCPFixer:0.0.1-SNAPSHOT'

}

```