Full Setup Procedure:

1) Download and Install Eclipse Oxygen
2) You need to check out 4 different projects from github. (Don't use eclipse git, use an external git client eg: gitkraken or github desktop)
>     1:EnderCore (branch 1.11)
>     2:EnderIO (branch 1.11-base)
>     3:EnderIO (branch 1.11-machines)
>     4:EnderIO (branch 1.11-conduits)
>     5:EnderIO (branch 1.11-invpanel)
Note: Yes, you need to treat those 3 branches of EnderIO as separate projects and make separate clones of them.

3) After cloning projects locally you will have 4 seperate folders (1 EnderCore and 3 EnderIO). Go into each from a command prompt and run 'gradlew setupDecompWorkspace'.
4) Set the gradle properties "useLocalEnderCore=true" and "useLocalEnderIOBase=true" so you can work on more than one project at a time (or locally edit out the dependencies. Never commit that change!)
5) Open up eclipse and create your workspace wherever you like
6) For each of the 4 projects, use file>import then 'Gradle> Existing Gradle Project' and select the folder you checked out the project
7) Wait for your Gradle Projects to sync (takes a while)
8) In EnderIO-Base you need to create a resource filter for CoFHLib. Filter out their "/lib" and the one class that doesn't compile.
8) Set your projects to depend on each other using Eclipse’s build path configuration (base depends on core, machines and conduits both depend on base, invpanel depends on machines and conduits). Also set them to export those dependencies.
9) Also in the build path configuration, set the external annotations for both "JRE System Library" and "Project and External Dependencies" to "/endercore/externalannotations".
9) Right click your Projects in Eclipse then Properties> Java Code Style> and import the formatting settings for Cleanup Code Templates and Formatter from the root folder of the base project
10) While in properties also select Java Editor> Save Actions. Set to Format Edited Lines and Organize Imports.
11) Still in properties, import the settings for the import order
12) The last setting you better change for the whole workspace: The warnings settings can be found as screenshots in the ‘doc’ folder. No import/export feature available in Eclipse :-(

See this in action: [YouTube](https://www.youtube.com/watch?v=fu14607Rueg) (thx to JoduWei)

OLD VIDEO: See me stumbling through this process: [YouTube](https://www.youtube.com/playlist?list=PLheN4gMpYfvh6iYi00mwQ5uOvds0nG38K) (this leaves out 2 of the projects and steps 10 to 14)

***

Thx to 'First to Fall'