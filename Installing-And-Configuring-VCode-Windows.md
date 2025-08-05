# Installing and Configuring Visual Studio Code on Windows #
Visual Studio Code (VS Code) is a lightweight yet powerful source code editor that supports a wide range of programming languages and tools. It's well-suited for developing C++ applications like Tonatiuh, especially when paired with extensions for Git, and debugging.

## Visual Studioc Code installation ##

 * Download the installer.
  * Visit the official [Visual Studio Code](https://code.visualstudio.com/) 
   * Download the latest installer comptible with your system architecture (typically the 64-bit version for modern Windows).
 * Run the Installer
 * Open just installed Visual Studio Code application
 * Install additional components
   * Go to the Extensions view and select the following:
      * C/C++ Extension Pack
      * Git Blame

## Download Tonatiuh code from the repository ##      
The next step to start developing Tonatiuh is to download the Tonatiuh code.
* Go to Source Control view

|                    [[images/developersguide/windows/VSSourceCodeView.jpg]]                       |
|:------------------------------------------------------------------------------|
| **Figure 1.** View of the Visual Code Source Control view.|
   * Click on "Clone Repository" button and write the Tonatiuh repository URL in the command palette:"https://github.com/iat-cener/tonatiuh.git"

|                    [[images/developersguide/windows/VSSourceClone.jpg]]                       |
|:------------------------------------------------------------------------------|
| **Figure 2.** View of the Visual Code with the URL definted to clone the repository.|
   * Select a directory where clone the repository into your computer.
   * Open just cloned repository.

## Configure to compile and run using MSYS2 and MinGW system ##      
By default VS Code is not configure to use MinGW compiler for the code development. For this reason, it is required to configure some compilation task. Additional task are required for execute Tonatiuh from the IDE:
 * Go to the Run view.
 * Click on _"create a launch.json file"_.
 * On the command pallete it is required to select the debugger. Select _"C++ (GDB)"_ if it is available. Otherwise, click Ctrl+Shift+P to show all the command availables and select _"C/C++: Change Configuration Provider..."_ and select _(none)"_ to disable active configuration (tipycally MCVS). Repeat the _"create a launch.json file"_ and select _"C++ (GDB)"_.
 * This action creates a _".vscode"_ folder in the workspace. This folder contains "launch.json" file. Open this file and complete it to configure to run Tonatiuh in debug mode (modify the paths to your system configuration):
 ```
{

    "version": "0.2.0",
    "configurations": [
        

        {
            "name": "Tonatiuh Debug",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/TonatiuhProject/bin/debug/Tonatiuh",
            "args": [],
            "cwd": "${workspaceFolder}/bin/debug",
            "environment": [
                {              
                    "name": "PATH",
                    "value": "C:\\msys64\\ucrt64\\bin;C:\\msys64\\usr\\bin;${workspaceFolder}/TonatiuhProject/bin/debug;${env:PATH}"
                },

            ],
            "stopAtEntry": false,
            "externalConsole": true,   // Importante para ver la GUI
            "MIMode": "gdb",
            "miDebuggerPath": "C:\\msys64\\ucrt64\\bin\\gdb.exe"
       }
    ]
}
```
 * Create a new file under _".vscode"_ folder to configure the rest task for compile and execute Tonatiuh. Rename it _"tasks.json"_in the workspace. This folder contains "launch.json" file. Open this file and complete it to configure to run Tonatiuh in debug mode:
```
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "qmake",
      "type": "shell",
      "command": "qmake TonatiuhProject.pro",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": [],
      "options": {
        "env": {
          "TONATIUH_ROOT": "${workspaceFolder}/TonatiuhProject",
          "PATH": "C:\\msys64\\ucrt64\\bin;D:\\Development\\MSYS2UCRT\\usr\\bin;"
        },
        "cwd": "${workspaceFolder}/TonatiuhProject"
        
      }
    },
     {
      "label": "make all",
      "type": "shell",
      "command": "Mingw32-make all",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": [],
      "options": {
        "env": {
          "TONATIUH_ROOT": "${workspaceFolder}/TonatiuhProject",
          "PATH": "C:\\msys64\\ucrt64\\bin;C:\\msys64\\usr\\bin;"
        },
        "cwd": "${workspaceFolder}/TonatiuhProject"
      }
    },
     {
      "label": "make Debug",
      "type": "shell",
      "command": "Mingw32-make -f Makefile.Debug",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": [],
      "options": {
        "env": {
          "TONATIUH_ROOT": "${workspaceFolder}/TonatiuhProject",
          "PATH": "C:\\msys64\\ucrt64\\bin;C:\\msys64\\usr\\bin;"
        },
        "cwd": "${workspaceFolder}/TonatiuhProject"
      }
    },
     {
      "label": "make Release",
      "type": "shell",
      "command": "Mingw32-make -f Makefile.Release all",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": [],
      "options": {
        "env": {
          "TONATIUH_ROOT":"${workspaceFolder}/TonatiuhProject",
          "PATH": "C:\\msys64\\ucrt64\\bin;C:\\msys64\\usr\\bin;"
        },
        "cwd": "${workspaceFolder}/TonatiuhProject"
      }
    },
     {
      "label": "distclean",
      "type": "shell",
      "command": "Mingw32-make distclean",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": [],
      "options": {
        "env": {
          "TONATIUH_ROOT": "${workspaceFolder}/TonatiuhProject",
          "PATH": "C:\\msys64\\bin;C:\\msys64\\usr\\bin;"
        },
        "cwd": "${workspaceFolder}/TonatiuhProject"
      }
    },
     {
      "label": "Tonatiuh",
      "type": "shell",
      "command": "${workspaceFolder}/TonatiuhProject/bin/release/Tonatiuh",
      "group": {
        "kind": "test",
        "isDefault": true
      },
      "options": {
        "env": {

          "PATH": "C:\\msys64\\ucrt64\\bin;C:\\msys64\\usr\\bin;${env:PATH}"
        }
      }
    }
  ]
}

```
## Building Tonatiuh ##
After configuring VSCode to work with Tonatiuh code, it is ready to begin with building process.
 * Go to _"Terminal"_ menu and select _"Run Task...".
 * In the list select "qmake" task. The Makefiles files generation process will start.
 * Once it finished, select "make all" task. The compilation process will take several minutes. 
 * To run Tonatiuh in release mode, select "_"Tonatiuh Release"_ task. The GUI of the application will be opened.



***
[Windows Configuration](https://github.com/iat-cener/tonatiuh/wiki/Installing-For-Windows) | [[Wiki Home|Home]]