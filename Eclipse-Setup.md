## Eclipse Setup

Setup of the royale-compiler project in Eclipse should be pretty straight-forward. There are 5 Eclipse projects which have dependencies on each other and they should all be imported into Eclipse:
1. `compiler`
2. `compiler-common`
3. `compiler-externc`
4. `compiler-jx`
5. `compiler-test-utils`

Aditonally, there is a classpath variable used in the `compiler` project which references `ANT_JAR`. A class path variable named `ANT_JAR` should be created in the Eclipse preferences which should reference the file named `ant.jar` located in the ant distribution on your computer.

### Setup Debug Configurations

*TO DO*