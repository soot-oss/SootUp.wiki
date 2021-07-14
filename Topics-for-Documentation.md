List of topics that should be documented, with examples/tutorials.

- Getting Started Basics
   - [ ] general Jimple Introduction (beginner level), changes from old Soot, a list of implications --> Validators
   - [ ] StmtGraph representation (former array of `Stmt`s, branching information stored inside the `BranchingStmt`s)
   
- Getting started examples (have the corresponding example code in a test folder so we are informed i.e. a test fails if code gets outdated -> maybe use: https://github.com/peaceiris/actions-gh-pages to deploy tutorial tests to pages from develop branch)
   - [ ] set up soot dependency (not really necessary but copy/paste code is always nice2have for an easy setup/beginning)
   - [ ] set up different input files and configuration (`Project`)
   - [ ] getting/retrieving a `SootClass` (`View`)
   - [ ] modifying an immutable `Body` and creating a new `SootClass`/ `View` containing those modifications
   - [ ] utilizing the 'FlowAnalysis` Framework
   - [ ] serializing a SootClass to .jimple (maybe incorporate Gitpod with JimpleLsp to view example code?)
   - [ ] Callgraph
   - [ ] BodyInterceptors
   - [ ] extending FutureSoot with a new Language


- When available
   - [ ] writing a `Project` back to bytecode


- Design decisions
   - non singleton -> parallelization
   - immutability -> threadsafety
   - open for multiple languages -> hybrid analysis across language borders e.g. hybrid apps using javascript/java without summaries/applying existing analysis code for both languages


tbc