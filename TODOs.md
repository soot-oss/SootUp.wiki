# Inputs
- [X] .java
- [X] .class
- [X] .jar
- [ ] .jimple 
- [ ] Multi-Release Jar files since Java 9  
- [ ] .war
- [ ] .apk

# IR
## Jimple
- [X] merge switch statement
### - getters for def and use
- [ ] AbstractStmt
  - [x] AbstractStmt
    - [x] JAssignStmt
    - [x] JidentitiyStmt
  - [ ] JReturnVoidStmt
  - [ ] JInvokeStmt
  - [ ] JNopStmt
  - [ ] JIfStmt
  - [ ] AbstractOpStmt
    - [ ] JThrowStmt
    - [ ] JReturnStmt
    - [ ] JExitMonitorStmt
    - [ ] JEnterMonitorStmt
  - [ ] JSwitchStmt
  - [ ] JGotoStmt
  - [ ] JBreakpointStmt
  - [ ] JRetStmt

 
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
- [ ] Determine which features are not supported

# Jimple Front End

# Algorithms
- [ ] Type Inference Algorithm 
- [ ] Body Interceptors(Transformers) in jb phase
  - [ ] ConditionalBranchFolder
  - [ ] DeadAssignmentEliminator
  - [ ] CopyPropagator
  - [ ] LocalNameStandardizer
  - [ ] TypeAssigner
  - [ ] UnusedLocalEliminator
  - [ ] Aggregator
  - [ ] LocalSplitter
  - [ ] UnreachableCodeEliminator
  - [ ] DuplicateCatchAllTrapRemover
  - [ ] CastAndReturnInliner
  - [X] NopEliminator
- [ ] Body Interceptors not in jb phase
  - [ ] Single Static Assignment
## Testing 
- [ ] Minimal tests for untyped Jimple
- [ ] Minimal tests for final Jimple after applying body interceptors 

# Call Graph Algorithm 
- [X] Type Hierarchy Resolver 
- [ ] CHA
- [ ] RTA
- [ ] VTA
- [ ] SPARK

## Testing
- [ ] Tests for Type Hierarchy Resolver 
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
   - [ ] Class A extends Class B and contains additional methods (which is not available in Class B)
   - [ ] Class A and extended class B inherit from Object class
- [ ] JCG Tests for call graph soundness

# Outputs 
- [ ] .jimple
- [ ] .class
- [ ] .jar
- [ ] .apk 

# Frameworks
- [ ] IFDS/IDE
- [ ] VASCO