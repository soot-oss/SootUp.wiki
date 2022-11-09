# From Files to an Analysis 

To start processing code, you will first need to define the *AnalysisInputLocation* in which it can be found. These are implemented in modules dedicated to processing different kinds of input such as Java bytecode or Java source code. As an example, let us assume you would like to analyze a directory containing source code of an application in combination with a directory containing byte code (i.e. class files) of a library. This can be done as follows:

```java
AnalysisInputLocation srcCode = new JavaSourcePathAnalysisInputLocation(Collections.singleton("dirWithJavaFiles"));
AnalysisInputLocation byteCode = new JavaClassPathAnalysisInputLocation("dirWithClassFiles");
```

As we would like to be able to analyze them together, SootUp gathers multiple input locations as a *Project*. When using Java, this can be created like this:

```java
JavaProject project = JavaProject.builder(new JavaLanguage(8)).addClassPath(srcCode).addClassPath(byteCode).build();
```

An additional goal of the SootUp project is to allow multiple scoped Views onto a `Project`, which is why a `Project` does not contain any methods to retrieve code. Instead, you need to create a `View`, e.g. by calling

```java
JavaView view = project.createFullView();
```

We can now access classes through `view` and perform analyses.

```java
SootClass aSpecificClass = view.getClass(fullView.getIdentifierFactory().getClassType("java.lang.String");
Collection<...> allClassesInView = view.getClasses();

TypeHierarchy typeHierarchy = TypeHierarchy.fromView(view);
```

# Modules
SootUp consists of multiple modules:
- `[...].callgraph` contains classes that are capable of building call graphs from a `View`
- `[...].core` contains essential parts of SootUp that all other modules depend on
- `[...].java.core` contains parts that are essential for analyzing Java code
- `[...].java.bytecode` contains e.g. input locations that support reading Java bytecode, e.g. `JavaClassPathAnalysisInputLocation`
- `[...].java.sourcecode` contains e.g. an input location that supports reading Java source code (`JavaSourcePathAnalysisInputLocation`)
- `[...].tests` contains test code that depends on all of the above modules