Full Setup Procedure:

1) Download and Install Eclipse Neon or newer (preferably with gradle plugins)
2) You need to check out 4 different projects from github. (Don't use eclipse git, use an external git client eg: gitkraken or github desktop)
>     1:EnderCore (branch 1.11)
>     2:EnderIO (branch 1.11-base)
>     3:EnderIO (branch 1.11-machines)
>     4:EnderIO (branch 1.11-conduits)
>     5:EnderIO (branch 1.11-invpanel)
Note: Yes, you need to treat those 3 branches of EnderIO as separate projects and make separate clones of them.

3) After cloning projects locally you will have 4 seperate folders (EnderCore and EnderIO). Go into each from a command prompt and run 'gradlew setupDecompWorkspace'. If you did decide to use eclipse run 'gradle eclipse' as well
4) Set the gradle properties "useLocalEnderCore=true" and "useLocalEnderIOBase=true" so you can work on more than one project at a time
5) Open up eclipse and create your workspace wherever you like
6) For each of the 4 projects, use file>import then either 'General>Existing Projects into Workspace' (if you used ‘bradley eclipse’) or 'Gradle> Existing Gradle Project' and select the folder you checked out the project
7) Wait for your Gradle Projects to sync (takes a while)
8) Set your projects to depend on each other using Eclipse’s build path configuration (base depends on core, machines and conduits both depend on base, invpanel depends on machines and conduits)
9) Right click your Projects in Eclipse then Properties> Java Code Style> and import the formatting settings for:Cleanup Code Templates and Formatter from the root folder of the base project
10) While in properties also select Java Editor> Save Actions. Set to Format Edited Lines and Organize Imports.
11) Still in properties, import the settings for the import order
12) The last setting you better change for the whole workspace: The warnings settings can be found as screenshots in the ‘doc’ folder. No import/export feature available in Eclipse :-(



***

Thx to 'First to Fall'