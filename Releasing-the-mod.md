# Update version numbers

Prior to pushing changes to the `main` branch.
The version numbers should ne manually updated in these files:

* version.json
* build.gradle
* src/main/java/mm/ModConstants.java

## version.json
Version info:
`{"modVersion":"0.1","minecraftVersion":"1.19.2"}`

## build.gradle
Version info:
`ext { modVersion = "0.1" mcVersion = "1.19.2" }`

## ModConstants.java
Version info:
``public static final String VERSION = "1.19.2-0.1";``

