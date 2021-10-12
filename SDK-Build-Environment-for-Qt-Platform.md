This page discusses how to build the Magic Lantern SDK for multiple platforms using the Qt and Open Inventor technologies.

# Table of Contents

* [Dependencies](#dependencies)
* [Details](#details)
  * Setup Build Environment
    * [Retrieve the Source](#retrieve-the-source)
  * Build SDK Source Code
    * [Build the Core util Library for Tools](#build-the-core-util-library-for-tools)
    * [Build the Core math Libraries](#build-the-core-math-libraries)
    * [Build the Digital Workprint Libraries](#build-the-digital-workprint-libraries)
    * [Build the Digital Playprint Libraries](#build-the-digital-playprint-libraries)
    * [Build the Digital Playprint Runtime Library for Tools](#build-the-digital-playprint-runtime-library-for-tools)
    * [Build the Mastering Library and Tools](#build-the-mastering-library-and-tools)

# Dependencies

TBD

# Details

## Retrieve the Source

````
git clone git@github.com:magic-lantern-studio/mle-core-util.git
git clone git@github.com:magic-lantern-studio/mle-core-math.git
git clone git@github.com:magic-lantern-studio/mle-core-dwp.git
git clone git@github.com:magic-lantern-studio/mle-core-dpp.git
git clone git@github.com:magic-lantern-studio/mle-core-parts.git
git clone git@github.com:magic-lantern-studio/mle-core-atk.git
````
* * *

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

* * *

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

* * *

## **Build the Digital Workprint Libraries**

These instructions build the Digital Workprint libraries for the Magic Lantern Studio tools and Rehearsal Player using the Qt Creator IDE.

  * Qt Project: _"$MLE_HOME/DigitalWorkprint/lib/qt/DWP/DWP.pro"_

Import the above Qt project by selecting **"File->Open File or Project..."**. This will bring up a directory dialog where you can navigate to the _DWP.pro_ project.

In the Qt Creator *Configure Project* page, choose the **Desktop Qt 5.15.2 clang 64bit** kit and select **"Configure Project"** button.

Build the project, using the **"Build->Build All Project"** pull-down menu. This will create a _build-DWP-Desktop_Qt_5_15_2_clang_64bit-Debug_ directory in _"$MLE_HOME/DigitalWorkprint/lib/qt"_ containing the build artifacts.

To install the library, change your working directory to  _build-DWP-Desktop_Qt_5_15_2_clang_64bit-Debug_ and type **"make install"**.

The library components that are built for the Magic Lantern SDK (OpenGL Target Platform) include 

Library | Directory Location | Component | Platform
------- | ------------------ | --------- | --------
_**libDWP.a**_ | _"$MLE_ROOT/lib/"_ | Magic Lantern SDK (Debug) | Linux
_**libDWP.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Linux
_**libDWP.dylib**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Mac OS
  
where MLE_ROOT is currently _/opt/MagicLantern_.

The executable components that are built for the Magic Lantern SDK include 

Executable | Directory Location | Component 
---------- | ------------------ | ---------
DWPChecker.exe | _"$MLE_ROOT/bin"_ | DWP Validation tool, Magic Lantern Studio (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

* * *

### **Build the Digital Playprint Libraries**

These instructions build the Digital Playprint libraries for the Magic Lantern Studio tools using the Qt Creator IDE.

  * Qt Project: _"$MLE_HOME/DigitalPlayprint/lib/qt/DPP.pro"_
 
Import the above Qt project by selecting **"File->Open File or Project..."**. This will bring up a directory dialog where you can navigate to the _DPP.pro_ project.

In the Qt Creator *Configure Project* page, choose the **Desktop Qt 5.15.2 clang 64bit** kit and select **"Configure Project"** button.

Build the project, using the **"Build->Build All Project"** pull-down menu. This will create a _build-DPP-Desktop_Qt_5_15_2_clang_64bit-Debug_ directory in _"$MLE_HOME/DigitalPlayprint/lib/qt"_ containing the build artifacts.

To install the library, change your working directory to  _build-DPP-Desktop_Qt_5_15_2_clang_64bit-Debug_ and type **"make install"**.

The library components that are built for the Magic Lantern Studio include 

Library | Directory Location | Component | Platform
------- | ------------------ | --------- | --------
_**libDPP.a**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Linux
_**libDPP.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Linux
_**libDPP.dylib**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Mac OS

where MLE_ROOT is currently _/opt/MagicLantern_.

* * *

### **Build the Digital Playprint Runtime Library for Tools**

These instructions explain how to build the Digital Playprint runtime component employed by the Magic Lantern Studio mastering tools using the Qt Creator IDE.

  * Qt Project: _"$MLE_HOME/DigitalPlayprint/runtime/qt/playprint.pro"_
 
Import the above Qt project by selecting **"File->Open File or Project..."**. This will bring up a directory dialog where you can navigate to the _playprint.pro_ project.

In the Qt Creator *Configure Project* page, choose the **Desktop Qt 5.15.2 clang 64bit** kit and select **"Configure Project"** button.

Build the project, using the **"Build->Build All Project"** pull-down menu. This will create a _build-playprint-Desktop_Qt_5_15_2_clang_64bit-Debug_ directory in _"$MLE_HOME/DigitalPlayprint/runtime/qt"_ containing the build artifacts.

To install the library, change your working directory to  _build-playprint-Desktop_Qt_5_15_2_clang_64bit-Debug_ and type **"make install"**.

The library components that are built for the Magic Lantern Studio include 

Library | Directory Location | Component | Platform
------- | ------------------ | --------- | --------
_**libplayprint.a**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Linux
_**libplayprint.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Linux
_**libplayprint.dylib**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) | Mac OS

where MLE_ROOT is currently _/opt/MagicLantern_.

### **Build the Mastering Library and Tools**

These instructions explain how to build the Digital Playprint library employed by the Magic Lantern Studio mastering tools. It also explains how to build the mastering tools.

  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/DPPGen/DPPGen.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/gentables/gentables.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/gengroup/gengroup.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/genscene/genscene.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/genmedia/genmedia.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/genmakefile/genmakefile.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/genppscript/genppscript.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/gendpp/gendpp.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/dumpgroup/dumpgroup.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/dumpscene/dumpscene.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/dumpmedia/dumpmedia.pro"_
  * Qt Project: _"$MLE_HOME/DigitalPlayprint/master/qt/dumpdpp/dumpdpp.pro"_

Import the above Qt projects by selecting **"File->Open File or Project..."**. This will bring up a directory dialog where you can navigate to the _.pro_ projects.

For each project, use the Qt Creator *Configure Project* page to choose the **Desktop Qt 5.15.2 clang 64bit** kit. Select the **"Configure Project"** button to initialize the configuration.

Build the project, using the **"Build->Build All Project"** pull-down menu. This will create a _build-xxx-Desktop_Qt_5_15_2_clang_64bit-Debug_ directory in _"$MLE_HOME/DigitalPlayprint/master/qt"_ containing the build artifacts. Note that "xxx" in _build-xxx-Desktop_Qt_5_15_2_clang_64bit-Debug_ is the name of the mastering component.

To install the library, change your working directory to  _build-xxx-Desktop_Qt_5_15_2_clang_64bit-Debug_ and type **"make install"**.

The library components that are built include 

Library | Directory Location | Component | Platform
------- | ------------------ | --------- | --------
_**libDPPGen.a**_ | _"$MLE_ROOT\lib"_ | Magic Lantern Studio Mastering Library (Debug) | Linux
_**libDPPGend.so**_ | _"$MLE_ROOT\lib\"_ | Magic Lantern Studio Mastering Library (Debug) | Linux
_**libDPPGend.dylib**_ | _"$MLE_ROOT\lib\"_ | Magic Lantern Studio Mastering Library (Debug) | Mac OS

where MLE_ROOT is currently _/opt/MagicLantern_.

The executable tools that are built include 

Exectuable | Directory Location | Component
---------- | ------------------ | ---------
_**gentables.exe**_ | _"$MLE_ROOT\bin"_ | Generates the tables (source code) for the title (Debug) 
_**gengroup.exe**_ | _"$MLE_ROOT\bin"_ | Generates the Group chunks for the DPP (Debug) 
_**genscene.exe**_ | _"$MLE_ROOT\bin"_ | Generates the Scene chunks for the DPP (Debug) 
_**genmedia.exe**_ | _"$MLE_ROOT\bin"_ | Generates the MediaRef chunks for the DPP (Debug) 
_**gendppscript.exe**_ | _"$MLE_ROOT\bin"_ | Generates a TCL script for laying out the DPP (Debug) 
_**gendpp.exe**_ | _"$MLE_ROOT\bin"_ | Generates a DPP using the TCL script (Debug) 
_**genmakefile.exe**_ | _"$MLE_ROOT\bin"_ | Generates a Makefile for the title (Debug)
_**dumpgroup.exe**_ | _"$MLE_ROOT\bin"_ | Dump the contents of a Group chunk (Debug) 
_**dumpmedia.exe**_ | _"$MLE_ROOT\bin"_ | Dump the contents of a MediaRef chunk (Debug) 
_**dumpscene.exe**_ | _"$MLE_ROOT\bin"_ | Dump the contents of a Scene chunk (Debug) 
_**dumpdpp.exe**_ | _"$MLE_ROOT\bin"_ | Dump the contents of a Digital Playprint (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.