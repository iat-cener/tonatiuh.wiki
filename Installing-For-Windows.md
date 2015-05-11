# Introduction #

To be able to develop Tonatiuh under Windows XP, Windows Vista or Windows 7, you need to install the MSYS shell environment, the MinGW C++ compiler, and a series of libraries. You will also need to install and configure an Integrated Development Environment, and the ancillary libraries and software infrastructure needed to automatize the generation of the program's documentation, to do unit testing and continuous integration.

Here you will find and overview of the overall process, together with links to the detailed instructions needed to execute every step of the process.

# Details #

To be able to develop Tonatiuh under Windows you need to:

  * Install the appropriate compilation and linking environment.
    * [Installing MinGW and MSYS](InstallingMinGWForWindows)

  * Install the third-party libraries needed by the program.
    * [Installing Qt](InstallingQtForWindows)
    * [Installing Simage](InstallingSimageForWindows)
    * [Installing Coin3D](InstallingCoin3DForWindows)
    * [Installing SoQt](InstallingSoQt)
    * [Installing Marble ](InstallingMarbleForWindows)
    * [Installing SQLite](InstallingQSLiteForWindows)


  * Install and configure the Integrated Development Environment.
    * [Installing and Configuring Eclipse](InstallingAndConfiguringEclipseForWindows)
    * [Installing Subversive](Installing_Subversive)
    * [Building Tonatiuh and plugins](BuildingTonatiuhUnderWindows)
    * [Debugging Tonatiuh with Eclipse](DebuggingTonatiuhOnWindiows)

  * Install Doxygen and configure it.
    * [Installing Doxygen](InstallingDoxygenForWindows)

  * Install the Unit Testing and Continuous Integration infrastructure.
    * [Install GoogleTest](InstallingGoogleTestForWindows)



[[Developer's Guide]] | [[Wiki Home|Home]]