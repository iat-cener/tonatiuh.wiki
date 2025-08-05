# Doxygen #

[Doxygen](http://www.stack.nl/~dimitri/doxygen/index.html) is a documentation generator for C++, C, Java, Objective-C, Python, IDL (versiones Corba y Microsoft), PHP, C#, and D. It is valid for Unix, Windows and Mac OS X.
Doxygen is the acronym of dox(document) gen(generator), source code documentation generator.


## Installation ##

The doxygen sources and binaies are available on the doxygen download [web page](https://www.doxygen.nl/download.html). For Windows you can download _doxygen binaries on a zip_ and extract them at _C:\msys64\doxygen_.

Alternativelly, use the MSYS2 system to install the corresponding package for doxygen.
```
pacman -S mingw-w64-ucrt-x86_64-doxygen
```

## Configure VS configuration for Doxygen ##

The creation of documentation has two step:
* Create the configuration step and configure it, and
* Generate the documentation

The first time that creates the documentation, it is required to create a configuration file by executing the command:
```
doxygen -g
```
After that, a _"Doxyfile"_ is created. Modify this document to define the project name, logo, file patterns, output folder, etc. After saving the changes execute:
```
doxygen Doxyfile
```
Now, the documentation is available in the path defined.

|                    [[images/developersguide/windows/DoxygenDocumentationHTML.jpg]]                       |
|:------------------------------------------------------------------------------|
| **Figure 1.** Example of the documentation generated for Tonatiuh.|

***
[Windows Configuration](https://github.com/iat-cener/tonatiuh/wiki/Installing-For-Windows) | [[Wiki Home|Home]]