## Obtaining a local copy of Tonatiuh ##

To build Tonatiuh using the C++ Eclipse IDE, the first thing you need to do is to download the Tonatiuh source code from the Subversion repository at Googlecode. To do this, execute Eclipse, click on the "Window" option in the menu bar, then click on "Open Perspective" and select "SVN Repository Exploring" as the perspective to open.

Once the "SVN Repository Exploring" is open under Eclipse, right click on the middle of the left panel titled "SVN Repositories". A pop-up menu will be displayed showing only one option titled "New". Left-click on it, and select the option titled "Repository Location..." (see Figure 1).

|     [[images/eclipse/Eclipse_SVN_RepositoryExploring01.png]]   |
|:---------------------------------------------------------------|
| **Figure 1.** Eclipse _"SVN Repository Exploring"_ perspective.|

This will display a pop-up dialog, with several tabs. Under the _"General"_ tab, in the dialog's URL field enter _"https://github.com/iat-cener/tonatiuh"_, then in the _"Label"_ section check the option _"Use repository URL as label"_ or the option _"Use a custom label"_.

If you are a member of the Tonatiuh software development team, enter your username and password, in the _"Authentication"_ section of the _"General"_ tab of the pop-up dialog.  If you are not a member of the team, leave this section blank to make an anonymous download of the Tonatiuh code.

Finally, check the option _"Validate Repository Location on finish"_, and click on the "Finish" button. After doing this, you will see the tree of the Tonatiuh Subversion code. To download the Tonatiuh code, including the code of the official Tonatiuh plug-ins, please, expand the _"trunk"_ subtree and right-click on the _"TonatiuhProject"_ folder. By doing this, you will trigger the display of a pop-up menu. On that menu, select the _"Check Out"_ option (see Figure 2). This will start the process of downloading the Tonatiuh code into your computer.


|            [[images/eclipse/Eclipse_SVN_CodeCheckout.png]]                 |
|:---------------------------------------------------------------------------|
| **Figure 2.** Eclipse _"SVN Repository Exploring"_ perspective pop-up menu.|

### Set up Tonatiuh as a C++ project ###
Once the process of checking out the Tonatiuh code finishes, please, open the C/C++ Eclipse Perspective. To do it, left-click on the _"Window_ option of the Eclipse main menu bar, select _"Open Perspective"_, then select _"Other..."_ and then select "C/C++ (default)"_and click on the "OK" button._

Within the C/C++ perspective, locate the _"Project Explorer"_ pane and right-click on the _"TonatiuhProject"_ folder. In the pop-up menu that will be displayed, click on _"New"_ and then on _"Convert to a C/C++ Project"_. This will display the _"Convert to a C/C++ project"_ dialog (see Figure 3).


In the _"Candidates for conversion"_ section of the dialog, verify that the folder _"TonatiuhProject"_ is checked. In the _"Convert to C or C++"_ section verify that the _"C++ Project"_ option is selected. In the _"Project options"_ section verify that the _"Specify project type"_ option is checked, that the selected _"Project type:"_ is _"Makefile project"_, and that the selected _"Toolchains"_ is _"Other Tool Chains"_. After all of the above is done, click on the _"Finish"_ button.

***
[[Developer's Guide]] | [[Wiki Home|Home]]