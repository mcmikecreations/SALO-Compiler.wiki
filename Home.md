Welcome to the SALO-Compiler wiki! It covers only default English notation, without the custom language translators.

**"Simple Assembler-Level Operation Compiler"** is a set of tools to compile **"Salo Unicode Text"** into executable windows files. As this project is open-source, implementations for other operating systems based on x86 architecture can be created with ease.

SALO-Compiler Folder structure:
* Include - include files for _Flat Assembler_, that is used to convert generated assembler code into a binary format.
* Salo Bodger - a tool that calls fasm in dll form to compile the file.
* Salo Compiler - a higher-level tool that uses the lower-level ones to compile a _.sut_ file.
* Salo Core - the main dll used during compilation. Includes a _translator_, a _preprocessor_, a _parser_, an _optimizer_, an _Abstract Syntax Tree generator_ and an _assembler_ (the bodger part).
* Resources - a few files used for settings and translation.
* Projects - a folder with the common library and sample projects with tests.

To find more about how to use the Salo language, refer to these pages:
- [Function structure](https://github.com/mcmikecreations/SALO-Compiler/wiki/Function-structure)
- [Accepted function and variable names]()
- [Data Types]()