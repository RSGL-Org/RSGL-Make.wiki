RSGL-Make has three types of variables, predefined variables that have a pre-picked name and that are used for compiling, predefined appendables which are used the same but can only be appended to, variables defined and used in the file, and argument-variables which can be defined in an argument.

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


There are also variables you can make on your own

ex.

        VAR = example

then you can also append to the variable, however, if you try to append to an undefined variable then you will get an error

ex. 

      VAR += /*.cpp

now you can use the variable by calling it in $() (eg. $(variable))  (this works for any kind of variable)

ex.

      bash{
           echo $(VAR)
      } 


argument variables are the last kind of variables

Argument variables are defined in a way that they can be changed as an argument to the RSGLMake command

You can define a argument variable two ways

      VAR ~= default

in this case, if the user does not add an argument for VAR, the value stays as the default, "default"

You can also make it so users are forced to add the argument (or they get a warning)

     VAR !=

GXX is the only per-defined variable that can become a argument variable

      GXX ~= g++

      GXX !=


Users can change argument variables by adding an argument to change it

ex.

      RSGLMake -GXX=/usr/bin/wineg++

