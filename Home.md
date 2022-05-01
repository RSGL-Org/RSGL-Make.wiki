Welcome to the RSGL-Make wiki!

RSGL-Make is a build system based on make and qmake (or what I’ve seen of it). 

RSGL-Make has very loose c-like syntax and is very easy to learn and I use. RSGL has three different functionalities 

[Variables](https://github.com/RSGL-Org/RSGL-Make/wiki/Variables)

[Functions](https://github.com/RSGL-Org/RSGL-Make/wiki/Functions)

[A project template generator](https://github.com/RSGL-Org/RSGL-Make/wiki/Templates)

There is also a [project example included in the repo](https://github.com/RSGL-Org/RSGL-Make/tree/main/examples)

# Installing

You can either build RSGLMake and simply work with the ./RSGLMake file however you wish, or you can install RSGLMake.

If you're using windows or macos (and you want to install) you will have to open the Makefile and change the LOCALBINPATH and BINPATH to your local bin path and your global bin path (or just one depending on how you want RSGLMake to install). 

After you've changed the vars (if you choose to) you can run

       make install # install for all users
       or 
       make local # install locally

or you can just build if you want to

     make build

You can also built and run the example code with

      make example

If you have vscode, you can also install the RSGLMake vscode extension

      make vscode