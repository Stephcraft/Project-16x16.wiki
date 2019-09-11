# Introduction
The game is developed with the [Eclipse IDE](https://www.eclipse.org/downloads/). The java project is the `source` folder, and the source code of the project is located in `source/src`.

**Why Eclipse ?**  
Because it is easier to organize source code files by using packages. The processing IDE does not support that feature *yet?*    

**What is processing ?**  
Processing is a simple java library mainly used to create visual art very easily. Here is the [Processing website](https://processing.org)

This wiki page will tell you step by step how to setup the project in eclipse:
1. Download
2. Import the project in eclipse
3. Link the required libraries to the project
4. JavaFX
5. Run the project

# Steps

### 1. Download
Download the latest version of eclipse here: https://www.eclipse.org/downloads/
<br><br><br>

### 2. Import the project in eclipse
Navigate to`File > Open Projects from File System...`

<img src="https://i.imgur.com/DaPSM5M.png" width=200/>

Click on **Directory...** and select the location of the `Project-16x16/source` folder  
Then click on **Finish** to import your project in eclipse

<img src="https://i.imgur.com/yNkAsuk.png" width=600/>
<br><br><br>

### 3. Link the required libraries to the project
Hover over your java project and right click, then navigate to `Build Path > Configure Build Path...`

<img src="https://i.imgur.com/ysBFM1F.png" width=400/>

Here is the list of all the libraries required by the project:
```
source/libraries/processing/core.jar
source/libraries/processing/gicentreUtil.jar
source/libraries/dm/dm.jar
source/libraries/javafx/javafx-swt.jar
source/libraries/javafx/javafx.base.jar
source/libraries/javafx/javafx.controls.jar
source/libraries/javafx/javafx.fxml.jar
source/libraries/javafx/javafx.graphics.jar
source/libraries/javafx/javafx.media.jar
source/libraries/javafx/javafx.swing.jar
source/libraries/javafx/javafx.web.jar
```
Click on **Classpath** in the tree view  
Then, add each of the jars by clicking on **Add JARs...**  
Finally, click on **Apply and Close**  

<img src="https://i.imgur.com/pgSFdU5.png" width=600/>
<br><br><br>

### 4. JavaFX

### 5. Run the project

---

The project is usign two libraries :

* `source/libraries/processing/core.jar`
* `source/libraries/dm/DM.jar`

css

## Steps
1. Use the `source` folder as the Java Project in Eclipse, **not** the entire Project16x16 repository
2. Import the two libraries listed above, check the **Help section** in this wiki if needed
4. if you have weird errors be sure to clean and refresh, check **Help section**
3. Run project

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