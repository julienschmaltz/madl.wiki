# Developer documentation


## Getting started

To compile the code.

Get the Haskell tool stack and then run:

- stack setup
- stack build
- stack test

See also our Circle CI configuration. 


## Organisation of the source tree

The source tree is organised following the structure suggested by the tool `stack`. 

- executables are in the app directory
- the main source code in src
- the code for testing in test
- several examples (also used as test cases and for bug reporting) are in the examples directory

The directory test follows the app and src directories. For instance, test code for app/Parser can be found in test/app/Parser.

### The MaDL Parser

This section gives the file dependencies for the Parser module. 

Executable: src/tools/Parser/parser-main.sh

Depends on: 
   - Parser.MadlParser
   - Parser.IncludeStatement
   - Parser.MadlTypeChecker
   - Parser.ASTTranslator
   - Utils.Executable
   - Utils.Text
   - Madl.Network

Directory src/lib/Parser

This directory contains:

* the MaDL Parser (MadlParser.hs)
* a type checker (MadlTypeChecker.hs)
* translation of the AST to the internal data structure representing a network (ASTTranslator.hs)

Files dependencies:
- Parser.MadlParser
   - Parser.MadlLexer
      - Utils.Text
   - Parser.MadlAST
      - Utils.Text
      - Madl.SourceInformation
   - Madl.SourceInformation.hs 
      - Utils.Text

- Parser.MadlTypeChecker
   - Utils.Either
   - Utils.Map
   - Utils.Text
   - Utils.tuple
   - Madl.Ast
   - Madl.SourceInformation

- Parser.ASTTranslator
   - Utils.Map
   - Utils.Text
   - Utils.Tuple
   - Madl.Network
   - Madl.MsgTypes
   - Madl.SourceInformation
   - Parser.MadlAST

- Parser.IncludeStatement
   - Utils.Map
   - Utils.Text
   - Utils.Tuple
   - Madl.SourceInformation
   - Parser.MadlAST
   - Parser.MadlParser