Full Setup Procedure:

1) Download and Install Eclipse Oxygen
2) You need to check out 2 different projects from github. (Don't use eclipse git, use an external git client eg: gitkraken)
>     1:EnderCore (branch 1.12)
>     2:EnderIO (branch master)

3) Make sure that CoFHLib repository is checked out in the enderio-base module (enderio-base/lib/CoFHLib is populated). Some Git clients (like GitKraken) does this for you, if not you need to do it manually. With the command-line client it can be done with the following two commands from the CoFHLib directory:
>     git submodule init
>     git submodule update

4) After cloning projects locally you will have 2 folders (1 EnderCore and 1 EnderIO). Go into each from a command prompt and run 'gradlew setupDecompWorkspace'.
5) In the EnderIO directory, rename the file `user.properties.example` to `user.properties`
6) Open up eclipse and create your workspace wherever you like
7) For each of the 2 projects, use file>import then 'Gradle> Existing Gradle Project' and select the folder you checked out the project. (Note: This will create one EnderCore project and 5 EnderIO projects in Eclipse.)
8) Wait for your Gradle Projects to sync (takes a while)
9) Set the EnderIO projects to depend on the EnderCore project using Eclipse’s build path configuration.
10) Also in the build path configuration, set the external annotations for both "JRE System Library" and "Project and External Dependencies" to "/endercore/externalannotations" (for all 6 projects).
11) Right click your Projects in Eclipse then Properties> Java Code Style> and import the formatting settings for Cleanup Code Templates and Formatter and Import Order from the doc/contribute folder of the base project (you can also do this globally for the workspace)
12) While in properties also select Java Editor> Save Actions. Set to Format Edited Lines and Organize Imports.
13) The last setting you better change for the whole workspace: The warnings settings can be found as screenshots in the ‘doc’ folder. No import/export feature available in Eclipse :-(

Slightly outdated: See this in action: [YouTube](https://www.youtube.com/watch?v=fu14607Rueg) (thx to JoduWei)

OLD VIDEO: See me stumbling through this process: [YouTube](https://www.youtube.com/playlist?list=PLheN4gMpYfvh6iYi00mwQ5uOvds0nG38K) (this leaves out 2 of the projects and steps 10 to 14)

***

Thx to 'First to Fall'