Object Oriented Programming or OOP (OOP) is a programming paradigm that uses objects in their interactions to design applications and computer programs. It is based on various techniques, including **inheritance**, **cohesion**, **abstraction**, **polymorphism**, **coupling**, and **encapsulation**.

**Encapsulation:** It deals with hiding irrelevant information from the users of a class and exposing the relevant information. The main goal of data encapsulation is to reduce the level of complexity of software development. By hiding the details of what is needed to perform an operation, using that operation is simpler.

Encapsulation is also used to protect the internal state of an object. By hiding the variables that represent the state of an object, modifications to the object are controlled through the methods. Any change in state is verified by the code in the methods. Furthermore, by hiding variables, the exchange of information between classes is eliminated. This reduces the amount of coupling possible in an application.

**Inheritance:** Inheritance is a reuse mechanism in object-oriented programming in which the common properties of various objects are exploited to form relationships with each other. The abstract and common properties are provided in the superclass, which is available for more specialized subclasses. It should be noted that Java does not support multiple inheritances, but it does support multiple interface inheritance.

When we say that a class B is inherited from another class A, then class B is known as a derived class (or subclass) and class A is called as a base class (or superclass). By inheritance, the derived class receives the behavior of the base class, so that all methods and visible member variables of the base class are available in the derived class. In addition to inherited behavior, the derived class specializes its behavior by adding or overriding the behavior of the base class.

**Polymorphism:** The word polymorphism comes from the Greek and means that it has several different forms. This is one of the essential concepts of object-oriented programming. Where inheritance relates to classes and (their hierarchy), polymorphism relates to methods of the object. In essence, the polymorphism occurs through the overloading and overwriting of the methods.

**Abstraction:** Denotes the essential characteristics of an object, where its behaviors are captured. Each object in the system serves as a model for an abstract "agent" that can perform work, report and change its state, and "communicate" with other objects in the system without revealing "how" these features are implemented. Processes, functions, or methods can also be abstracted, and, when they are, a variety of techniques are required to extend an abstraction. The abstraction process allows selecting the relevant characteristics within a set and identifying common behaviors to define new types of entities in the real world.

## Reserved words "Keywords"

*Keywords* are reserved words used by the Java Programming Language and cannot be used as identifiers.

|     |     |     |     |     |
|:---:|:---:|:---:|:---:|:---:|
|abstract|continue|for|new|switch|
|assert|default|goto|package|synchronized|
|boolean|do|if|private|this|
|break|double|implements|protected|throw|
|byte|else|import|public|throws|
|case|enum|instanceof|return|transient|
|catch|extends|int|short|try|
|char|final|interface|static|void|
|class|finally|long|strictfp|volatile|
|const|float|native|super|while|

## Comments

Java supports 3 types of comments that help us to document the programs and improve their readability. The Java compiler ignores comments, so the computer does nothing when the program runs.

**End of line comment:**

```java
// This is an end-of-line comment.
```

**Multi-line comments:**

```java
/ * This is a multi-line comment.
It can be divided into several lines. * /
```

**JavaDoc Comments:** The javadoc utility program reads these comments and uses them to prepare the documentation for the program in HTML format

```java
/ **
   * This is a JavaDoc comment.
   * /
```

## Access modifiers

Access modifiers determine the level of visibility (and therefore access) for a Java entity (a class, method, or field). Access modifiers allow you to apply effective encapsulation. If all member variables of a class can be accessed from anywhere, there is no point in putting these variables in a class and there is no point in encapsulating data and methods in a class.

Java supports 4 access modifiers:

- **Public:** The public access modifier is the most liberal. If a class or its members are declared public, it can be accessed from any other class, regardless of the package limit.
- **Protected:** The protected attributes can be accessed by the classes of the same package (package) and by the subclasses of the same package, but they cannot be accessed by subclasses of another package, although inherited protected variables can be accessed off the first class. A protected attribute can only be modified by classes in the same package, however, if a subclass is declared then that subclass is in charge of providing the means to access the protected attribute.
- **Default:** The default access modifier allows access to a member if it is within the same package. There is no explicit keyword for the default access modifier.
- **Private:** The private access modifier is the strictest access modifier. A private member of the class cannot be accessed from outside the class; only members of the same class can access these private members.

|Accessibility|Inside the same class|Subclass inside package|Subclass outside package|Another class inside the package|Another class outside the package|
|:---:|:---:|:---:|:---:|:---:|:---:|
| Public | Yes | Yes | Yes | Yes | Yes |
| Protected | Yes | Yes | Yes | Yes | No |
| Default | Yes | Yes | No | Yes | No |
| Private | Yes | No | No | No | No |

## Declaration of a class

Classes are the foundation of Object-Oriented Programming. A class is a template that defines the shape of an object; in it, data (states) and methods (behaviors) that will operate on that data are grouped. In java, a class is defined with the class keyword.

```java
// Package name
package com.course.java;

// Import used to include outer classes.
import com.course.java.Util;

/ ** JavaDoc Comments. * /
[access_modifier] class class_identifier {

    // Comment for a variable.
    [access_modifier] value_type value_identifier;
    
    // Comment for a method.
    [access_modifier] return_type method_identifier ([arguments]) {
    
    }
    
}
```

A class has only the following allowed access modifiers and they are optional:
- **public:** The class can be used by objects that are outside the current package.
- **abstract:** It is used to indicate that the class is abstract, this means that the class can contain methods without implementation. An abstract class is designed to be a superclass and cannot be instantiated.
- **final:** Indicates that the class cannot have subclasses.

## Objects

A class is a pattern or template for creating multiple objects with similar characteristics.

Defines the variables and methods of the class. Declare the capabilities of the class. However, before these capabilities can be used, an object must be created.

An object is an instantiation of a class. That is, an object is made up of
memory allocated for class member variables. Each object has its
own set of member variables.

The following occurs when an object is created:
- The keyword "new" is used to create an instance of a class.
- Memory is physically allocated for the new instance of the class.
- Any static initializer is executed.
- A constructor is invoked for the initialization of the object.
- An Object reference is returned.

The state of an object is usually hidden from the object's users and is reflected in the value of its instance variables. The behavior of an object is determined by the methods it has. This is an example of data encapsulation.

Objects in Java are always allocated on the heap. The "heap" is an area of ​​memory that is used for dynamically allocated memory, such as objects. In Java, objects are allocated in a program and then released by the JVM. This memory freeing is called garbage collection, and it is done automatically by the JVM. An application has little control over this process. The main benefit of this technique is the minimization of memory leaks.

The declaration of an object is a variable that can refer to an object, it has the following form:

```java
[access_modifier] Class_name reference_identifier = new Class_name ();
```

## Constructor

Constructors are used to initializing an object. Every time an object is created, a constructor runs. A default constructor is one that has no arguments and is provided automatically for all classes. This constructor will initialize all instance variables to the default values.

However, if the developer provides a constructor, the compiler's default constructor is no longer added. The developer will need to explicitly add a default constructor. It is good practice to always have a default constructor with no argument.

## Allowed identifiers

Legal identifiers must be composed of only Unicode characters, numbers, currency symbols, and underscores.

- Identifiers **must** begin with a letter, a currency symbol ($), or an underscore. **Identifiers cannot start with a digit.**
- After the first character, identifiers can contain any combination of letters, currency symbol($), or underscores.
- In practice, there is no limit on the number of characters that identifiers can contain.
- **"Keywords" cannot be used as identifier names.**
- Identifiers in Java are case-sensitive.

Oracle recommends a standard for naming identifiers:

- **Classes and Interfaces:** The first letter must be capitalized, and if several words are linked to form the name, the first letter of the internal words must be capitalized (a format that is sometimes called "CamelCase" ). For classes, names must generally be nouns. For interfaces, the names should normally be adjectives.

```java
public class Automobile {}
public interface Drive {}
```

- **Methods:** The first letter must be lowercase, then normal CamelCase rules should be used. Also, nouns should typically be verb and noun pairs.

```java
public getTiresNumber () {}
```

- **Variables:** Like methods, the CamelCase format should be used, but starting with a lowercase letter. Oracle recommends short and meaningful names, which sound good to us.

```java
public String numberTires;
```

- **Constants:** Java constants are created by marking static and final variables. They must be named using capital letters with underscores as separators.

```java
public static final NUMBER_OF_DOORS;
```