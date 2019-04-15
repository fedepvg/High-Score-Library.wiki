# Installation

* **Download:**


First of all you have to download the Library from Releases or here: https://github.com/fedepvg/High-Score-Library/releases/download/v1.0/HighScore-Lib-v1.0.zip

Once you've done that, you need to extract the content of the file in your project directory. This will have two folders: include and lib.

* **Installation:**

To use the library you will need to configure your IDE. Here I will explain how to do this on Visual Studio.

### First step

* In the project properties, go to C/C++>General.
* There you will find "Additional Include Directories". Here you have to add the path of the "include" folder. For example "C:\Project\include".
* This step is to make the compiler recognize your header file.

## Second step

* Again in the project properties, go to Linker>General.
* There you will find "Additional Library Directories". Here you have to add the path of the "lib" folder. For example "C:\Project\lib".
* This step is to make the linker recognize your lib file.

## Third step

* This step will be diferent on Release and Debug configurations.
* Go to project properties>Linker>Input
* * There you will find "Additional Dependencies". Here you have to add the name of the .lib file you need(the one that have -d is for Debug). For example "HighScoreLib.lib".

## Fourth Step

* Use it!!