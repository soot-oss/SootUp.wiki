# Inputs
- [X] .java
- [X] .class
- [X] .jar
- [X] .jimple 
- [X] Multi-Release Jar files since Java 9  
- [X] .war
- [X] .apk

# IR
## Jimple
- [X] merge switch statement
- [X] getters for def and use
 
# Java Source Code Front End
## Language Features
- [X] Java 7 
- [ ] Annotation, not modeled yet. 
- [ ] Java 8: Lambda expression
- [ ] Java 8: Method reference e.g. Object::toString
- [ ] Java 8: Default method in interfaces
- [ ] Java 9: Private methods in interfaces
- [ ] Java 9: Module
- [ ] Java 9: Annonymous Diamond Operator
- [ ] Java 9: Try with Resources Concise 
## Testing 
- [X] Minimal tests for all features

# Java Byte Code Front End
## Language Features 
- [X] Features in this list are supported: https://github.com/secure-software-engineering/soot-reloaded/wiki/Supported-constructs-of-the-Java-language

# Jimple Front End

# Algorithms
- [x] Type Inference Algorithm / TypeAssigner
- [X] Body Interceptors(Transformers) in jb phase
  - [X] ConditionalBranchFolder
  - [X] DeadAssignmentEliminator
  - [X] CopyPropagator
  - [X] ConstantPropagatorAndFolder
  - [X] LocalNameStandardizer
  - [X] UnusedLocalEliminator
  - [X] Aggregator
  - [ ] LocalSplitter
  - [ ] LocalPacker
  - [ ] TrapTightener
  - [X] UnreachableCodeEliminator
  - [X] DuplicateCatchAllTrapRemover (is now handled directly in the StmtGraph)
  - [X] CastAndReturnInliner
  - [X] NopEliminator
- [ ] Body Interceptors not in jb phase
  - [ ] Single Static Assignment

## Testing 
- [X] Minimal tests for untyped Jimple
- [ ] Minimal tests for final Jimple after applying body interceptors 

# Call Graph Algorithm 
- [X] Type Hierarchy Resolver 
- [X] CHA
- [X] RTA
- [ ] VTA
- [ ] SPARK

## Testing
- [X] Tests for Type Hierarchy Resolver 
   - [x] Class A extend Class B (ClassInheritanceTest.java)
   - [x] Class A extends abstract Class B (AbstractClassInheritanceTest.java)
   - [x] Class A implement interface B (InterfaceImplementationTest.java)
   - [x] Class A implement interface B and interface B extends another interface (InterfaceInheritanceTest.java)
   - [x] Class A override Class B methods (MethodOverridingTest.java)
   - [x] Transitivity (If A extends B and B extends C, then A extends C) (InheritanceTransitivityTest.java)
   - [x] Multiple interface implementation (MultiInterfaceImplementationTest.java)
   - [x] Class A access data in Class B directly (InheritPublicDataTest.java)
   - [x] Class A access data in Class B through public methods (InheritDataWithPublicMethodTest.java)
   - [x] Class A access data in Class B through protected methods (InheritDataWithProtectedMethodTest.java)
   - [x] Class A extends Class B and contains additional methods (which is not available in Class B)
   - [x] Class A and extended class B inherit from Object class
- [ ] JCG Tests for call graph soundness

# Outputs 
- [X] .jimple
- [ ] .class
- [ ] .jar
- [ ] .apk 

# Frameworks
- [X] IFDS/IDE
- [ ] VASCO