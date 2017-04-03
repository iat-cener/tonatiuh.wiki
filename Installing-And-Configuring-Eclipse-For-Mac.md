[[images/eclipse/eclipseIcon.png]]

[Eclipse](http://www.eclipse.org/) is an open source community whose projects are focus on building an extensible development platform, runtimes and application frameworks for building, deploying and managing software across the entire software lifecycle.

## Installing eclipse ##
  * Download _"Eclipse IDE for C/C++ Developers"_ from the eclipse website at http://www.eclipse.org/downloads/.
  * Extract the files from the archive into _Applications_ directory.
  * Run the Eclipse executable from the folder and when asked for a workspace set it to /Applications/eclipse/workspace.


## Configuring Eclipse for Tonatiuh ##
  * You can edit the general project options in Eclipse by navigating Window->Preferences->General->Editors. 

>[[images/eclipse/fileAssociations.png]]

Under File Associations add the new types:
 1.     .ui  /usr/local/Trolltech/Qt-4.7.0/bin/designer
 2.     .ts  /usr/local/Trolltech/Qt-47.0/bin/linguist


To install svn to download and update Tonatiuh follow the corresponding installation procedures [Installing Subversive](https://github.com/iat-cener/tonatiuh/wiki/Installing-Subversive).

***
[Mac Configuration](https://github.com/iat-cener/tonatiuh/wiki/Installing-For-Mac) | [[Wiki Home|Home]]