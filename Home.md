# Welcome to the [JSGameIDE](http://patrickpissurno.com.br/JSGameIDE/) wiki!
Here you'll find anything you need to know to start using this powerful tool. Good luck!

## Requirements
- [Microsoft .NET Framework 4.0](https://www.microsoft.com/pt-br/download/details.aspx?id=17851)

## Getting started
1. Download the [latest version](https://github.com/patrickpissurno/JSGameIDE/releases/download/Update3-pre/JSGameIDE_Update3.1_Preview.zip) of the IDE and extract it to a folder (_Desktop_, _Appdata). Please **do not** extract it to the Program Files folder.
2. Open JSGameIDE.exe and select NEW, to create a new project.

Now everything is configured. For more information on how to use the basic features of the IDE, take a look on [this tutorial](https://github.com/patrickpissurno/JSGameIDE/wiki/Tutorial:-Creating-a-simple-platformer-game)

## Setting up the Windows Export Module
This module **REALLY** requires the [Microsoft .NET Framework 4.0](https://www.microsoft.com/pt-br/download/details.aspx?id=17851) to work. Please install it first to avoid unexpected errors.

1. Download [this .zip](https://github.com/patrickpissurno/JSGameIDE-Player/archive/master.zip) and copy all the contents into a folder named 'SDK' inside the program directory. If the folder does not exists, just create it. The .sln file and all the other files must be placed inside the SDK folder, without the JSGameIDE-Player-master folder.
2. Then, download the [packages.zip](https://drive.google.com/file/d/0ByZImqmnJbREb2lCWnEwanRQUUU/view?usp=sharing) file and extract its content to the root of the 'SDK' folder.

It should look like this:

![SDK folder after installation](http://i.imgur.com/waHaOyh.png)

3. Now just click Build >> Build >> Windows and wait.
4. Once the builder has finished, a message "Build sucess." should appear meaning that everything is OK.
5. Open the Project Directory and look for a folder called Build. There should be a folder called Win inside, which is the output for the Windows Build.
6. Open the <your-game-name>.exe and test

If you followed the steps, everything should be working fine. Any bugs, errors or sugestions, please send me an e-mail at: contato@patrickpissurno.com.br