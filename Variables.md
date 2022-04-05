RSGL-Make has two types of variables, predefined variables that have a pre-picked name and that are used for compiling, predefined appendables which are used the same but can only be appended to and variables defined and used in the file.

Predefined variables/appendables include 

SOURCE - the source files to be compiled (appendable)

ex. 

       SOURCE += main.cpp

ARGS - args used for compiling (appendable)

ex. 

       ARGS += -g

LIBS - which libraries are to be compiled in (appendable) 

ex. 

       LIBS += -lRSGL

OUTPUT - The compiled output file name

ex. 

       OUTPUT = output

GXX - the compiler (cmd or path) to be used

ex. 

       GXX = g++

you can also set GXX to NO-COMP if you do not want the compile command to run at all

ex.
     
        GXX = NO-COMP
