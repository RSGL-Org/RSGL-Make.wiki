RSGL-Make has two types of functions, predefined functions, and regular functions. 

Predefined functions are functions defined and ran by the parser, there are only 5 predefined functions 

OS functions - OS functions run if the user is using the specified OS for example:

     windows{
          bash{
               echo windows
          }
     }
     linux{
          bash{
               echo linux
          }
     }
     macos{
          bash{
               echo macos
          }
     }

The bash and pash functions both run commands from the function, however, the pash function runs them after (post) compiling

      bash{
          echo hi, we're about to compile
      }

      pash{
          echo finished compiling
      }
