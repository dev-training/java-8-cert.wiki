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