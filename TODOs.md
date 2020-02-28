# 0. Inputs
- [X] .java
- [X] .class
- [X] .jar
- [ ] .jimple 
- [ ] Multi-Release Jar files since Java 9  
- [ ] .war
- [ ] .apk

# 1. Java Source Code Front End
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

# 2. Java Byte Code Front End
## Language Features 
- [ ] Determine which features are not supported

## Algorithms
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

# 3. Call Graph Algorithm 
- [X] Type Hierarchy Resolver 
- [ ] CHA
- [ ] RTA
- [ ] VTA
- [ ] SPARK

## Testing
- [ ] Tests for Type Hierarchy Resolver 
- [ ] JCG Tests for call graph soundness
- [ ] Class A extend Class B
- [ ] Class A extends abstract Class B
- [ ] Class A implement interface B
- [ ] Class A override Class B methods
- [ ] Class A extends Class B and contain additional methods (which is not available in Class B)
- [ ] Class A access data in Class B through public methods
- [ ] Class A access data in Class B through protected methods
- [ ] Class A access data in Class B directly
- [ ] Class A and extended class B inherit from Object class
- [ ] Transitivity (If A extends B and B extends C, then A extends C)
- [x] Multiple interface implementation

# 4. Outputs 
- [ ] .jimple
- [ ] .class
- [ ] .jar
- [ ] .apk 

# 5. Frameworks
- [ ] IFDS/IDE
- [ ] VASCO