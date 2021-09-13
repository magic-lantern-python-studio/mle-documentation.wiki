This page discusses how to build the Magic Lantern SDK for multiple platforms using the Qt and Open Inventor technologies.

# Table of Contents

* [Dependencies](#dependencies)
* [Details](#details)
  * Setup Build Environment
    * [Retrieve the Source](#retrieve-the-source)
  * Build SDK Source Code
    * [Build the Core util Library for Tools](#build-the-core-util-library-for-tools)
    * [Build the Core math Libraries](#build-the-core-math-libraries)

# Dependencies

TBD

# Details

## Retrieve the Source

````
git clone git@github.com:magic-lantern-studio/mle-core-util.git
git clone git@github.com:magic-lantern-studio/mle-core-math.git
````

## **Build the Core _util_ Library for Tools**

These instructions build the Core util libraries for the Magic Lantern Studio tools using Qt Creator.

  * Qt Project: _"$MLE_HOME/Core/util/qt/mlutil/mlutil.pro"_

Import the above Qt project by selecting **"File->Open File or Project..."**. This will bring up a directory dialog where you can navigate to the _mlutil.pro_ project.

In the Qt Creator *Configure Project* page, choose the **Desktop Qt 5.15.2 clang 64bit** kit and select **"Configure Project"** button.

Build the project, using the **"Build->Build All Project"** pull-down menu. This will create a _build-mlutil-Desktop_Qt_5_15_2_clang_64bit-Debug_ directory in _"$MLE_HOME/Core/util/qt"_ containing the build artifacts.

To install the library, change your working directory to  _build-mlutil-Desktop_Qt_5_15_2_clang_64bit-Debug_ and type **"make install"**.
  
The library components that are built include 

Library | Directory Location | Component | Platform
------- | ------------------ | --------- | --------
_**libmlutil.a**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Linux
_**libmlutil.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Linux
_**libmlutil.dylib**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Mac OS

where MLE_ROOT is currently _/opt/MagicLantern_.

## **Build the Core _math_ Libraries**

These instructions build the Core math libraries for the Magic Lantern Studio tools, the Magic Lantern SDK for the OpenGL target, and the Magic Lantern Rehearsal Player. The Qt Creator IDE development tool is used.

  * Qt Project: _"$MLE_HOME/Core/math/qt/mlmath/mlmath.pro"_

Import the above Qt project by selecting **"File->Open File or Project..."**. This will bring up a directory dialog where you can navigate to the _mlmath.pro_ project.

In the Qt Creator *Configure Project* page, choose the **Desktop Qt 5.15.2 clang 64bit** kit and select **"Configure Project"** button.

Build the project, using the **"Build->Build All Project"** pull-down menu. This will create a _build-mlmath-Desktop_Qt_5_15_2_clang_64bit-Debug_ directory in _"$MLE_HOME/Core/math/qt"_ containing the build artifacts.

To install the library, change your working directory to  _build-mlmath-Desktop_Qt_5_15_2_clang_64bit-Debug_ and type **"make install"**.

The library components that are built for the Magic Lantern SDK (OpenGL Target Platform) include 

Library | Directory Location | Component | Platform
------- | ------------------ | --------- | --------
_**libmlmath.a**_ | _"$MLE_ROOT/lib/"_ | Magic Lantern SDK (Debug) | Linux
_**libmlmath.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Linux
_**libmlmath.dylib**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Mac OS
  
where MLE_ROOT is currently _/opt/MagicLantern_.

## **Build the Digital Workprint Libraries**

These instructions build the Digital Workprint libraries for the Magic Lantern Studio tools and Rehearsal Player using the Qt Creator IDE.

  * Qt Creator: _"$MLE_HOME/DigitalWorkprint/lib/linux/.project"_

Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libDWP* project.

In the Eclipse *ProjectExplorer*, right-click on the **libDWP** project and select **"Build Project"** from the pop-up menu.

> Note: Before building, you may need to first regenerate the autoconf environment. The easiest way to do this is from the command line. In a terminal, change to the project directory (i.e. *"cd $MLE_HOME/DigitalWorkprint/lib/linux"*) and then run **"make distclean"**).

To install the library, right-click on the **libDWP** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built for the Magic Lantern SDK (OpenGL Target Platform) include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libDWP.a**_ | _"$MLE_ROOT/lib/"_ | Magic Lantern SDK (Debug) 
_**libDWP.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 
  
where MLE_ROOT is currently _/opt/MagicLantern_.

The executable components that are built for the Magic Lantern SDK include 

Executable | Directory Location | Component 
---------- | ------------------ | ---------
DWPChecker.exe | _"$MLE_ROOT/bin"_ | DWP Validation tool, Magic Lantern Studio (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.