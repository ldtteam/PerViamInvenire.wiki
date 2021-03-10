## Installation: Player
To install PerViamInvenire as a modder you need to perform the following steps:
1) Add the LDTTeam Maven repository to your project:
```groovy
repositories {
    maven {
        name 'LDTTeam - Modding'
        url 'https://ldtteam.jfrog.io/ldtteam/modding/'
    }
}
```
2) Determine which version of PerViamInvenire you want to depend on using [CurseForge](https://www.curseforge.com/minecraft/mc-mods/perviaminvenire).
3) Add the PerViamInvenire API-jar as a Compile-time and the PerViamInvenire Main-jar as a Run-time dependency:
```groovy
dependencies {
    compileOnly fg.deobf("com.ldtteam:PerViamInvenire:${project.exactMinecraftVersion}-${project.perViamInvenireVersion}:api")
    runtimeOnly fg.deobf("com.ldtteam:PerViamInvenire:${project.exactMinecraftVersion}-${project.perViamInvenireVersion}:universal")
}
```