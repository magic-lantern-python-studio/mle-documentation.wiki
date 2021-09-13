This page discusses how to build the Magic Lantern SDK for multiple platforms using the Qt and Open Inventor technologies.

# Table of Contents

* [Dependencies](#dependencies)
* [Details](#details)
  * Setup Build Environment
    * [Retrieve the Source](#retrieve-the-source)
  * Build SDK Source Code
    * [Build the Core util Library for Tools](#build-the-core-util-library-for-tools)

# Dependencies

TBD

# Details

## Retrieve the Source

````
git clone git@github.com:magic-lantern-studio/mle-core-util.git
````

## **Build the Core _util_ Library for Tools**

These instructions build the Core util libraries for the Magic Lantern Studio tools using Qt Creator.

  * Qt Project: _"$MLE_HOME/Core/util/qt/mlutil/mlutil.pro"_

Import the above Qt project by selecting **"File->Open File or Project..."**. This will bring up a directory dialog where you can navigate to the _mlutil.pro_ project.

In the Eclipse *ProjectExplorer*, right-click on the **libmlutil** project and select **"Build Project"** from the pop-up menu.

> Note: Before building, you may need to first regenerate the autoconf environment. The easiest way to do this is from the command line. In a terminal, change to the project directory (i.e. *"cd $MLE_HOME/Core/util/linux/build"*) and then run **"make distclean"**).

To install the library, right-click on the **libmlutil** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libmlutil.a**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug)
_**libmlutil.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.