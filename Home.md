Welcome to the StarCore wiki!  
This wiki will guide you through the use of the plugin and what it is intended for. For a quick installation guide for server owners, please see below
# Server Owner - Installation Guide
1. Download the plugin from an official source. 
2. Put the downloaded file into your `plugins` folder
3. **RESTART** the server to let the plugin generate the files and folders it needs
4. Configure the plugin as you wish in the config.yml file as you see fit
# Developer - Installation Guide
1. Choose a Build Tool (EX: Maven or Gradle)
2. Add the repository (See the repository section for Maven and Gradle blocks)
3. Take a look at the [releases page](https://github.com/StarDevelopmentLLC/StarCore/releases) to figure out which version you need
3. Add the dependency (See the dependency section for Maven and Gradle blocks), replace `<version>` with your chosen version
4. Follow the rest of the wiki pages for how to use the library
## Repository
### Maven
```
<repository>
    <id>stardev-releases</id>
    <url>https://repo.stardevllc.com/releases</url>
</repository>
```
### Gradle
```
maven { url 'https://repo.stardevllc.com/releases' }
```
## Dependency
### Maven
```
<dependency>
    <groupId>com.stardevllc</groupId>
    <artifactId>StarCore</artifactId>
    <version>{VERSION}</version>
    <scope>provided</scope>
</dependency>
```
### Gradle
```
compileOnly 'com.stardevllc:StarCore:{VERSION}'
```