Soot currently aims to support Java 6 to Java 10. To ensure compatibility, the test suite will cover the following constructs, which might not necessarily be an exhaustive list of all features:

*Java 19*
*Java 18*
*Java 17*
*Java 16*

*Java 15*
- Strings over multiple Lines

*Java 14*

*Java 13*
- Assignments of Switch in context with Yield

*Java 12*
- Arrow Notation in switchcase

*Java 11*
- TypeInference for lambda functions

*Java 10*
- Using type inference by declaring `var x = "";` in Java 10

*Java 9*
- Declaring modules
- Concise try-with-resources [2]
- Anonymous diamond [2]
- Private interface methods [2]

*Java 8*
- Default method implementations in interfaces
- Calling default interface method implementation from implementing class: `@Override public void foo() { FooInterface.super.foo(); }`
- `static` methods in interfaces
- Declaring a method accepting a lambda-expression
- Calling a method accepting a lambda-expression
- Annotating a type with an annotation, e.g. `List<@Nonnull String>`
- Method references, e.g. `Object::toString` or `""::toString`
- [Repeating annotations](https://openjdk.java.net/jeps/120)

*Java 7*
- `switch` on Strings
- try-with-resources
- Diamond operator for generics: `List<String> l = new ArrayList<>();`
- Declaring an `int` using a binary literal
- Using underscores in `int` literals, e.g. `0b0111_1111_1111_1111_1111_1111_1111_1111`
- Multi-catch (`try { ... } catch (IOException | RuntimeException e) { ... }`)

*Java 6*
- Strings containing Unicode characters
- Using `αρετη` as a method name
- Using `αρετη` as a class name
- Abstract class definition
- Declaring a `short`/`byte`/`char`/`int`/`long`/`float`/`double` variable
- Declaring a method returning a `short`/`byte`/`char`/`int`/`long`/`float`/`double`
- Declaring a method accepting a `short`/`byte`/`char`/`int`/`long`/`float`/`double`
- Declaring a reference type variable (e.g. `String`)
- assert-Statements, e.g. `assert "" != null`;
- `break` keyword in `while(...) { if (...) { break; } }`
- `break` and `case` keywords in `switch`-statements
- `switch` on enums, ints
- `continue` keyword in `while(...) { if (...) { continue; } }`
- try-catch-finally
- do-while-loop
- while-loop
- for-loop
- foreach-loop (`for (int x : arrayOfInts) { ... }`)
- if-else
- Extending from a class
- Implementing an interface
- Declaring an enum
- Declaring an enum with a constructor
- Declaring a final variable
- Declaring a final method
- `instanceof`-check
- Methods declared as `native` (might be difficult)
- Create new instances using the `new` keyword
- Visibility-modifiers (private, protected, public, no modifier)
- `return`-statements
- `static` methods
- `static` variables
- Calling a method defined in a superclass using `super.foo()`
- `synchronized` methods
- `synchronized` blocks inside methods
- Referencing `this`
- Throwing an Exception
- `throws` declarations on methods
- Declaring a `transient` variable
- Declaring a `volatile` variable
- Initializing a variable with `null`
- Annotating a variable/method/class with an annotation like `@Nonnull`
- Applying multiple annotations to one element
- Declaring an `int` using a decimal/hex/octalliteral
- Declaring an `int` using the unary operators `+`/`-`: `int x = -3`
- Declaring a `long` using the `l` or `L` suffix on a number literal
- Using floating point literals in decimal / scientific notation, e.g. `6.022137e+23f`
- Using character literals like `'a'`, more examples in 3.10.4 [1]
- Escape sequences in strings, e.g. `"\""`
- String concatenation using `+`, e.g. `"\u005c" + "b"` 
- Numeric operations on all kinds of types, see 4.2.2, 4.2.4 [1], including prefix/postfix operators
- Bitwise operations on `byte` and `int`
- Boolean operations, see 4.2.5 [1]
- Comparing two reference type objects with `==`
- Declaring arrays of primitive types as well as reference types
- Declaring multi-dimensional arrays
- Array initializers (`int[] a = { ... }` and `int[] a = new int[] { ... }`)
- Accessing array elements
- Virtual method invocations
- Static method invocations
- Generic type parameters on classes
- Generic type parameters on methods
- Upper bounds for generic type parameters, even multiple upper bounds: `<A extends Foo & Bar>`, also `<? extends Foo>` and `<? super Foo>`
- Using a generic class as a raw type (e.g. `List x = new ArrayList();`)
- Declaring an inner class
- Calling a method of the outer class from within a non-static inner class
- Declaring a static inner class
- Casting between number types
- Unchecked cast in generic method
- Automatic widening: `int x = 0; long y = x;`
- Autoboxing
- Declaring constructors
- Variable shadowing
- Method overloading
- Method overriding
- static imports of methods
- Declaring a _named_ class _inside_ a method
- Declaring an anonymous class inside a method
- Declaring a field with an initializer
- Creating a new block inside a method: `void foo() { { /* Some code here */ } }`
- Declaring an interface
- Declaring an annotation interface: `@interface Annotation { ... }`, including a default value such as `int currentRevision() default 1;`
- Reflection using `Foo.class`, `boolean.class`
- Declaring a static initializer: `class Foo { static { ... } }`
- Statement evaluation like `b = b + (b = 3);`
- Using parentheses to define evaluation order: `b = ((1 + 2) * 3);`
- Inheriting from two interfaces that both declare the same method and calling that method
- The empty statement: `;`
- Labeled statements
- Breaking out of an outer loop using `break` and labels
- Condition operators: `x == null ? "" : x.toString();`

[1] https://docs.oracle.com/javase/specs/jls/se12/jls12.pdf

[2] https://jakewharton.com/androids-java-9-10-11-and-12-support/#concise-try-with-resources