RSGL-Make has two kinds of functions, predefined functions which are ran by and used by the parser directly based on a predefined keyword, and defined functions which are defined in the RMakefile function and ran by the user 

Pre-defined functions include
bash - runs commands in the function 
     
     bash{
       echo hi
     }

pash - runs commands from the function after running compiling your code 

    pash{
     echo finished
    }

OS functions - runs function if you’re using that OS or not 

    linux{
      bash{
          echo on linux 
      }
    }
    windows{
      bash{
          echo on windows
      }
    }
    macos{
      bash{
          echo on macos
      }
    }

You can also create your own function with the same syntax, that function can be run by adding an argument for the function to `RSGLMake`
Ex: 

    func{ 
      bash{ 
        echo running function
      }
    }

`RSGLMake func