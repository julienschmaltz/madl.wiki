# Developer documentation

## Organisation of the source tree

The first level contains README, LICENSE, and top-level files used to build the project.
The top-level is refined into the following sub-directories:

* src: source code
* tst: code related to testing
* examples: examples of MaDL models
* doc: documentation


### The 'src' directory

The source code is structured in the following sub-directories:

* lib: containing all general code used as libraries
* tools: MaDL tools built using the libraries in lib

The 'lib' sub-directory has the following structure:

* Madl: directory with datastructures
* Utils: utilities, for instance, for working with text, maps, etc.
* Parser: directory with general code for the MaDL Parse

### The 'tst' directory

## The MaDL Parser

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