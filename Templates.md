You can generate project templates with RSGLMake as well with the `-project` argument

The arguments for generating a template include

1) -name : the name of the project (required)

ex. `RSGLMake -project -name=name -noRSGL`

2) -size : the size of the window (required for an RSGL project)

ex. `RSGLMake -project -name=name -size=500x500`

3) -noRSGL : if the project is not an RSGL project

ex. `RSGLMake -project -name=name -noRSGL`

4) -postRun : should the program auto run after you compile?

ex. `RSGLMake -project -name=name -size=500x500 -postRun`

5) -help : outputs al the arguments

ex. `RSGLMake -project -help`