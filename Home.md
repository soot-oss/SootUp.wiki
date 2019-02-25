The purpose of the FutureSoot project is to make [Soot](https://github.com/Sable/soot) future-proof. The focus of this project lies on restructuring Soot away from a framework that makes heavy use of singletons, towards a lighter library that can easily be included in other projects. To speed up the execution time, an additional important aspect is the parallelization of the execution of analysis algorithms.

FutureSoot will consists of three parts, as shown in the following figure.

[[/images/project-architecture/project-architecture-overview.svg|Project architecture overview]]

The core part of FutureSoot is the FutureSoot library. It converts Java bytecode as well as Java source code into an extended version of the [Jimple](https://en.wikipedia.org/wiki/Soot_(software)#Jimple) intermediate representation as base for analysis algorithms. The extensions support detailed mapping of the IR back to source code positions that record precise start and end line and column numbers; while Java bytecode does not have such detail, it is readily available in source front ends.  The library will be published as Maven project to be included in other software projects.

The other parts make use of the FutureSoot library. The console application will allow the execution of code analysis on the command line, and the [LSP](https://microsoft.github.io/language-server-protocol/) plug-in will allow the integration of FutureSoot into development environments, such as [Eclipse](https://www.eclipse.org/), [IntelliJ IDEA](https://www.jetbrains.com/idea/), and many others supporting LSP.

The LSP integration depends on precise source position information, since all information is communicated in LSP in terms of precise source positions.

This GitHub repository contains the FutureSoot library. The other parts will be developed in independent repositories.
