## Introduction
The game is made using the [Eclipse IDE](https://www.eclipse.org/downloads/). The source code of the project is located in `source`. But there are also prototype sketches located in `sketch`.
The project is usign two libraries :

* `source/libraries/processing/core.jar`
* `source/libraries/dm/DM.jar`

## Steps
1. Use the `source` folder as the Java Project in Eclipse, **not** the entire Project16x16 repository
2. Import the two libraries listed above, check the **Help section** in this wiki if needed
4. if you have weird errors be sure to clean and refresh, check **Help section**
3. Run project

#### Why Eclipse ? 
Because it is easier to organize a project with multiple files by using packages. The processing IDE does not support that feature \**yet?*\*. 

#### What is processing ?
Processing is a simple java library mainly used to create visual art very easily. [Processing website](https://processing.org)

## Help

#### Add libraries to eclipse project
```
right click on the project folder > Build Path > Add external Archive
```
#### Remove libraries 
```
right click on the project folder > Build Path > Configure Build Path
```

#### If you have weird errors try
```
Project > Clean...
right click on the project folder > Refresh
```