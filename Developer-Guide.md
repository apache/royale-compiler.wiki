This document is intended for people planning to make changes to, and fix bugs in, the Royale Compiler.

The Royale Compiler is a set of Java projects.  Eclipse is used by most of the developers working on the compiler, but you can just use any text editor and Apache Maven or Apache Ant to compile and test your changes.   For Eclipse setup instructions see this document [Eclipse Setup](Eclipse-setup).

The compiler uses several third-party libraries.  The ActionScript parsing is handled by Antlr 3.  MXML parsing uses JFlex.  SWF output uses JBurg.  SWF output also uses LZMA for SWF compression.  JS output uses Google Closure Library. JUnit is used for testing.  And Apache Commons and Guava are used throughout.  Volunteers who want to consolidate the parsing to use, say, Antlr 4 are welcome.

The compiler projects are (in dependency order):