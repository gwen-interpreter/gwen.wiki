[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
Development
===========

Getting Started
---------------

- If you are a developer
  - See our [DEV guide](Development-Guide) for a quick introduction to the development environment and a short tutorial on how to build an evaluation engine and mix it into the interpreter. 
- If you are a user (and have found yourself here)
  - You can download and install an [available engine](Evaluation-Engines#Available-engines) and start using it.

Building from Source
--------------------

If you would like to build a binary from the source:

1. Download and install [Java 7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html) 
2. Download and install the latest [sbt](http://www.scala-sbt.org/) version
3. Download a [Git client](http://git-scm.com/downloads) 
4. Clone the gwen source repository at https://github.com/gwen-interpreter/gwen 
5. Change to the directory where you cloned the gwen source
6. Run `sbt test` to compile and run all tests and verify that all is OK
7. Run `sbt package` to build a JAR file
   - This will create a _gwen-[version].jar_ file in the 
     _target/scala-[version]_ folder relative to your current directory

