Open Eclipse. In the main menu select _"Help"_ and then _"Install New Software"_. This will display a pop-up menu titled _"Install"_. In the field _"Work with"_ select _"--All Available Sites--"_. This selection will trigger a search that will take some time to finish. Please, wait until the search ends.

At the end of the search, the dialog's tree view will be populated with many lists and items. Expand the _"Collaboration"_ list, select only the item _"Subversive SVN Team Provider"_, and click on the "Next" button (see Figure 1).


|                [[images/eclipse/Eclipse_available_software.png]]                       |
|<img src="images/eclipse/Eclipse_available_software.png" width="200px" height="200px" />|
|:---------------------------------------------------------------------------------------|
| **Figure 1.** View of the Eclipse IDE and the _"Install / Available Software"_ dialog. |

In the next Install dialog's screen titled _"Install Details"_ click again on the _"Next"_ button. Then, in the screen titled _"Review Licenses"_ check the option _"I accept the terms of the license agreement"_ and click on the _"Finish"_ button.

Once the software installation process ends, you will be prompted to restart Eclipse. Click on the _"Restart Now"_ button, to do it. At the restart of Eclipse you will be presented a new _"Welcome"_ view(see Figure 2).

|           [[images/eclipse/Eclipse_welcome_overview.png]]                 |
|:--------------------------------------------------------------------------|
| **Figure 2.** Eclipse's _"Welcome"_ view after installing the SVN plug-in.|

Now, go to the Windows menu and select _"Open Perspective"_, and then _"SVN Repository Exploring"_. The first time you select this perspective, a pop-up dialog will be displayed entitled _"Install Connectors"_. Within the dialog you will be informed that in order for the SVN plug-in and the Eclipse perspective _"SVN Repository Exploring"_ to work, you need to install one of the SVN connector listed on the dialog (see Figure 3).


|[[images/eclipse/Marble_svn_connectors.png]]|
|:-------------------------------------------------------------------|
| **Figure 3.** Eclipse's Subversive SVN Connectors selection dialog.|

Select the SVN Connector titled _"SVN Kit version"_ and follow the instructions of the subsequent dialogs, clicking on their _"Next"_ button, and accepting the licence agreements you are presented, until the installation process starts.

During the installation of the connector and related software you will get a _"Security Warning"_ from Eclipse, stating that _"you are installing software that contains unsigned content"_ and asking you if you want to continue with the installation. Say yes, by clicking on the security warning dialog's _"OK"_ button.

At the end of the software installation process you will be asked to restart Eclipse, please, do so by clicking on the _"Restart Now"_ button.

Once this is done, any time you will upload a file to a Subversion repository, the corresponding mime-type will automatically be set for that file.

Now, if you are a member of Tonatiuh's software development team, please, go to the wiki page [Upload to Repository](Upload to Repository) for instructions on how to check out Tonatiuh's source files, how to update your local copy of the Tonatiuh, and how to commit code changes to Tonatiuh's SVN repository at Googlecode.

If you are not a member of Tonatiuh's software development team, but you are, however, interested in downloading a copy of the most current version of the Tonatiuh's source code, please, go to the wiki page [Anonymous Download](Anonymous Download) for instructions on how to carry out an anonymous download of the Tonatiuh code.

*** 
[Windows Configuration](Installing For Windows) | [Windows 64 bit Configuration](Installing For Windows64) | [Linux Configuration](Installing For Linux) | [Mac Configuration](Installing For Mac) |
[[Wiki Home|Home]]