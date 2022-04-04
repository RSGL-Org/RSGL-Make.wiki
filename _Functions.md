RSGL-Make has two kinds of functions, predefined functions which are ran by and used by the parser directly based on a predefined keyword, and defined functions which are defined in the RMakefile function and ran by the user 

Pre-defined functions include
bash - runs commands in the function 
       bash{
     echo hi
pash - runs commands from the function after running compiling your code 
    pash{
     echo finished
    }
OS functions - runs function if you’re using that OS or not 
``    linux{``
      ``echo on linux ``
    ``}``
    ``windows{``
      ``echo on windows``
    ``}``
    ``macos{``
      ``echo on macos ``
    ``}``
