The **FutureSoot** project consists of three parts, as shown in the following figure.

[[/images/project-architecture/project-architecture-overview.svg|Project architecture overview]]

The core part of FutureSoot is the FutureSoot library. It converts Java bytecode as well as Java source code into the [Jimple](https://en.wikipedia.org/wiki/Soot_(software)#Jimple) intermediate representation as base for analysis algorithms. The library will be published as Maven project to be included in other software projects.

The both other parts make use of the FutureSoot library. The console application will allow the execution of code analysis on the command line, and the [LSP](https://microsoft.github.io/language-server-protocol/) plug-in will allow the integration of FutureSoot into development environments, such as [Eclipse](https://www.eclipse.org/), [IntelliJ IDEA](https://www.jetbrains.com/idea/), and many others supporting LSP.

This GitHub repository contains the FutureSoot library. The other parts will be developed in independent repositories.
