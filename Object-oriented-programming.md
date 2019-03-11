#### What are the different techniques of reusing code? You have below inheritance. Goldfish is new type and it can only swim. How to solve this problem?

Animal | eat(),walk()
-------------- GoldFish
Person Dog swim()

#### You've engine, tyre, door class. Use them to design car type. 
[Hint: use dependency injection]

#### You've a table fan and a ceiling fan. How do you model it using OOP principles.

#### Give an example where LSP is violated.
https://softwareengineering.stackexchange.com/questions/170138/is-this-a-violation-of-the-liskov-substitution-principle  
https://stackoverflow.com/questions/43878518/solid-principle-lsp-violation

#### What are the differences between procedure-oriented languages and object-oriented languages?
_Procedure Oriented Language:_
PO Language is fully concentrates on Procedures/functions/methods. It normally works as a 
sequence of actions as seen in flowchart or in any algorithm. It follows top-down approach. It totally focuses on methods and not the data which is utilized by methods. In PO languages if data is used by many methods then its declared as global data but there is a problem if we do that, what is that, if we forgot or by mistake if we consume that data in some other method than it comes with problem. Mostly these scenarios happen in large systems. 

Example: COBOL, PASCAL, C, FORTRAN etc. 

_Object Oriented Language:_
OO concepts says it thinks about data and binds that data and methods those are manipulating that data into one entity known as object and then utilize that object into system. It uses bottom up approach.

Example: C++, Java, C#, VB.Net etc. 

There are some fundamental concepts of OO Language which a language has to follow to be a truly OO language. 

* OBJECT
* CLASS
* ABSTRACTION
* ENCAPSULATION
* DATA HIDING / INFORMATION HIDING
* INHERITANCE
* POLYMORPHISM

#### List features of object oriented programming.
Object oriented programming features: 
Follows bottom up approach.
Emphasis is on data.
Programs are divided into objects.
Functions and data are bound together.
Communication is done through objects.
Data is hidden.

#### List features of procedure oriented programming. 
Procedure oriented programming features:
Follows top down approach.
Emphasis is on procedure.
Programs are divided into functions.
Data moves around freely.

#### What is Object Oriented programming?
According to Wikipedia, Object-oriented programming (OOP) is a programming paradigm that uses "objects" and their interactions to design applications and computer programs. Programming techniques may include features such as abstraction, encapsulation, inheritance, and polymorphism. 

#### Explain basic features of Object Oriented Programming.
**_Abstraction_**
_Abstraction is a process of identifying the relevant qualities and behaviors an object should possess. _
Let’s take an example to understand abstraction. A Laptop consists of many things such as processor, motherboard, RAM, keyboard, LCD screen, wireless antenna, web camera, USB ports, battery, speakers etc. To use it, you don't need to know how internally LCD screens, keyboard, web camera, battery, wireless antenna, speaker’s works.  You just need to know how to operate the laptop by switching it on. The intrinsic details are invisible. Think about if you would have to call to the engineer who knows all internal details of the laptop before operating it. This would have highly expensive as well as not easy to use everywhere by everyone. So here the Laptop is an object that is designed to hide its complexity.

Think if you need to write a piece of software to track the student’s details of a school, you may probably need to create Students objects. People comes in all different backgrounds, educational qualifications, locations, hobbies, ages and have multiple religion, language but in terms of application, an student is just a name, age, class and roll number, while the other qualities are not relevant to the application. Determining what other qualities (background, qualifications, location, hobbies etc) are in terms of this application is abstraction.
In object-oriented software, complexity is managed by using abstraction. Abstraction is a process that involves identifying the critical behavior of an object and eliminating irrelevant and complex details. A well thought-out abstraction is usually simple, and easy to use in the perspective of the user, the person who is using your object.

**_Encapsulation_**
_Encapsulation is a method for protecting data from unwanted access or alteration by packaging it in an object where it is only accessible through the object's interface._ Encapsulation is often referred to as information hiding. But both are different. In fact information hiding is actually the result of Encapsulation. Encapsulation makes it possible to separate an object's implementation from its original behavior - to restrict access of its internal data. This restriction facilitates certain details of an object’s behavior to be hidden. This allows to protect an object's internal state from corruption by its user.
It is the mechanism by which Abstraction is implemented. In other words you can say that it is the result of the Encapsulation. For example, the Laptop is an object that encapsulates many technologies/hardware that might not be understood clearly by most people who use it.

_Encapsulation is the ability of an object to hide its data and methods from the rest of world._ It is one of the fundamental principles of OOPs.
Say we create a class, named Calculations. This class may contain a few members in form of properties, events, fields or methods. Once the class is created, we may instantiate the class by creating an object out of it. The object acts as an instance of this class, members of the class are not exposed to the outer world directly, rather, they encapsulated by the class.

![encapsulation](https://github.com/jyotiprasadpal/useful-resources/blob/master/images/encapsulation.png)

_Inheritance_
_Inheritance is the ability to define a new class or object that inherits the behavior and its functionality of an existing class. The new class or object is called a child or subclass or derived class while the original class is called parent or base class._ 
For example, in a software company Software Engineers, Sr. Software Engineers, Module Lead, Technical Lead, Project Lead, Project Manager, Program Manager, Directors all are the employees of the company but their work, perks, roles, responsibilities differs. So in OOP, the Employee base class would provide the common behaviors of all types/level of employee and also some behaviors properties that all employee must have for that company. The particular sub class or child class of the employee would implement behaviors specific to that level of the employee. So by above example you can notice that the main concept behind inheritance are extensibility and code reuse (in this case you are extending the Employee class and using its code into sub class or derived class).
Polymorphism
As name suggests, Polymorphism means an ability to assume different forms at different places. In OOP, it is a language's ability to handle objects differently based on their runtime type and use. Polymorphism is briefly described as "one interface, many implementations". Polymorphism is a characteristic of being able to assign a different meaning or usage to something in different contexts - specifically, to allow an entity such as a variable, a function, or an object to have more than one form. 
There are two types of polymorphism.
1.	Compile time polymorphism - It is achieved by overloading functions and operators 
2.	Run time polymorphism - It is achieved by overriding virtual functions
Let’s say you have a class that have many Load methods having different parameters, this is called Compile time polymorphism. Let’s take another example where you have a virtual method in the base class called Load with one parameter and you have redefined its functionality in your sub class by overriding base class Load method, this is called Run time polymorphism.

#### State some of the advantages of object oriented programming?
Some of the advantages of object oriented programming are as follows: -
1) A clear modular structure can be obtained which can be used as a prototype and it will not reveal the mechanism behind the design. It does have a clear interface.
2) Ease of maintenance and modification to the existing objects can be done with ease.
3) A good framework is provided which facilitates in creating rich GUI applications.
Data hiding helps create secure programs.
Redundant code can be avoided by using inheritance.
Multiple instances of objects can be created.
Work can be divided easily based on objects.
Inheritance helps to save time and cost.
Easy upgrading of systems is possible using object oriented systems.
What are the problems faced by the developer using object oriented programming language?
These are some of the problems faced by the developer using object oriented language they are: -
1) Object oriented uses design patterns which can be referred to as anything in general.
2) Repeatable solution to a problem can cause concern and disagreements and it is one of the major problems in software design.

#### What are the basic concepts of OOPs?  
The following are the basic concepts of OOPs:
Classes, Objects, Data abstraction and encapsulation, Polymorphism, Inheritance, Message Passing, and Dynamic Binding.

#### What is data encapsulation?  
Wrapping up of member data and member functions together in a class is called data encapsulation.

#### What is data abstraction?  
Data abstraction refers to the act of providing only required features and hiding all the non-essential details for usage.

#### Explain the abstraction and encapsulation principle.  
Abstraction means hiding the internal details and just exposing the functionality. For Example:-When you change the gear of your car, you know the gears will be changed without knowing how they are functioning internally. Abstraction focuses on the outside view of an object (i.e. the interface)

Encapsulation means put the data and the function that operate on that data in a single unit(information hiding) .Encapsulation prevents clients from seeing its inside view, where the behavior of the abstraction is implemented. 
Go to the source! Grady Booch says (in Object Oriented Analysis and Design, page 49, second edition):
"Abstraction and encapsulation are complementary concepts: abstraction focuses on the observable behavior of an object... encapsulation focuses upon the implementation that gives rise to this behavior... encapsulation is most often achieved through information hiding, which is the process of hiding all of the secrets of object that do not contribute to its essential characteristics." 
In other words: abstraction = the object externally; encapsulation (achieved through information hiding) = the object internally,
_Example 1: _
In the .NET Framework, the System.Text.StringBuilder class provides an abstraction over a string buffer. This buffer abstraction lets you work with the buffer without regard for its implementation. Thus, you're able to append strings to the buffer without regard for how the StringBuilder internally keeps track of things such the pointer to the buffer and managing memory when the buffer gets full (which it does with encapsulation via information hiding).
_Example 2: _
_Encapsulation is defined as the process of wrapping up the data members and member functions together into a single unit. It is dependent on the object data type._
_Abstraction is the process of eliminating unnecessary details thereby highlighting the important features. It is independent of the object data type._

A real world example, consider you have setup a big building(say a company), the details regarding materials used to built (glass, bricks), type of work, manager of the company, number of floors, design of the building, cost of the building etc. can be classified as ABSTRACTION. Whereas, type of glass or bricks (grey one or red one) used, who all work for which all departments and how they work, cost of each and every element in the building, etc, comes under Data ENCAPSULATION.
 Abstraction-outer layout, used in terms of design
Encapsulation-inner layout, used in terms of implementation.

#### What is the advantage of encapsulation in object oriented programming?
Encapsulation is important because it maintains object integrity. By providing only the most necessary means of data access in the interface, we can prevent unwanted changes to the object’s state through hidden, or encapsulated, methods and properties. With well defined interfaces that rarely change, user interactions and unit testing become oblivious to changes in implementation. 
One advantage is that with encapsulation, when using objects, the object need not reveal all its attributes and behaviors. In good Object-Oriented Design (at least what is generally accepted as good), an object should only reveal the interfaces needed to interact with it. Details not pertinent to the use of the object should be hidden from other objects. It is really the fundamental concept of Object-Oriented. Whenever the interface/implementation paradigm is covered, we are really talking encapsulation. This encapsulation pertains equally to data and behavior.
Another big advantage of encapsulation is that it makes using information for unintended purposes more difficult, and this reduces logic errors.

#### What is the difference between encapsulation and data hiding?  
There are a lot of pretty much different concepts. Three a little bit related are Info Hiding, Data Hiding and Encapsulation. 
With no details, you may use all terms as a synonyms, but still if you are talking about Paradigm or Concept of OOP you should clearly understand the difference. 
So, Data Hiding is a concept of making all the data (fields) private e.g. not accessible from the other objects, classes, APIs in the system. The only class/object/API have to know about the data and how to operate them. Private fields with accessors is a good example. 
As for the Info Hiding - this more about the methods. Now, you are trying to hide e.g. make private the implementation of methods, to hide the design decisions. For example, you API should return Interface Object reference but not Class Object reference and then another client API wouldn't know how you API is implemented. For example, if you are getting cash in ATM you should just type your pin a get your money and you don't really know how they are transferred to you from you balance. 
Finally, the Encapsulation is much more than just Data Hiding. Some folks do think this about data, some - about methods. I should say this about both. Also, I'm not in favour of talking about Hiding at all when you describe the incapsulation term. My call is that the Encapsulation is logical integration of the data and/or the function within one entity (class, object, package, library, API etc) with or without hiding them from another entities. Also, I believe that one more very important thing is that Function (operations, responsibility, scope of methods) is encapsulated the only in the case if there is now any other entity with the same (or very similar) Function in the system. 
And few samples to sum up. If we clearly understand all the concept than we may say three following things about our application: 
1. Library Blah encapsulate all operations (methods) needed to work with the Database. 
2. Design decisions that were made during implementation of Library Blah are hidden within the library. 
3. All the data that are transferred from/to the Database through Library Blah are hidden within appropriate Transfer Objects and accessible only through their accessors.

#### What are ADTs?  
ADTs stand for abstract data types. Classes which provide data abstraction are referred to as ADTs.

#### What is inheritance?  
The process of inheriting the properties of one object by another object is called inheritance.

C# supports two types of Inheritance mechanisms:
1) Implementation Inheritance 
2) Interface Inheritance

#### What is Implementation Inheritance?   
When a class (type) is derived from another class (type) such that it inherits all the members of the base type it is Implementation Inheritance.

#### What is Interface Inheritance?   
When a type (class or a struct) inherits only the signatures of the functions from another type it is Interface Inheritance. 

In general, Classes can be derived from another class, hence support Implementation inheritance. At the same time Classes can also be derived from one or more interfaces. Hence they support Interface inheritance. Structs can derive from one more interface, hence support Interface Inheritance. Structs cannot be derived from another class they are always derived from System.ValueType.

#### Give example of Implicit and Explicit Interface Implementations.
As mentioned before .Net support multiple implementations, the concept of implicit and explicit implementation provide safe way to implement methods of multiple interfaces by hiding, exposing or preserving identities of each of interface methods, even when the method signatures are the same.
Let's consider the interfaces defined below:  
```
interface IDisposable
{
    void Dispose();
} 
```

Here you can see that the class Student has implicitly and explicitly implemented the method named Dispose() via Dispose and IDisposable.Dispose.   
```
class Student : IDisposable  
{  
    public void Dispose()  
    {  
        Console.WriteLine("Student.Dispose");  
    }  

    void IDisposable.Dispose()  
    {  
        Console.WriteLine("IDisposable.Dispose");  
    }  
}    
```

#### What are the advantages of inheritance?
Inheritance offers the following advantages --
1.Developement model closer to real life object model with hierarchical relationships
2.Reusability -- facility to use public methods of base class without rewriting the same
3.Extensibility -- extending the base class logic as per business logic of the derived class
4.Data hiding -- base class can decide to keep some data private so that it cannot be altered by the derived class

#### Discuss how derived class access to base class members.
A derived class has access to the public, protected, internal, and protected internal members of a base class. Even though a derived class inherits the private members of a base class, it cannot access those members. However, all those private members are still present in the derived class and can do the same work they would do in the base class itself. For example, suppose that a protected base class method accesses a private field. That field has to be present in the derived class in order for the inherited base class method to work properly.

#### Why doesn't the Java language support multiple inheritance?
Whenever you find yourself asking why Java has or does not have some feature, consider the design goals behind the Java language. With that in mind, I started my search by skimming through "The Java Language Environment" by James Gosling and Henry McGilton (Sun Microsystems), a white paper published in May 1996 that explains some of the reasoning behind Java's design. 
As the white paper states, the Java design team strove to make Java:  
* Simple, object oriented, and familiar  
* Robust and secure  
* Architecture neutral and portable  
* High performance  
* Interpreted, threaded, and dynamic  

The reasons for omitting multiple inheritance from the Java language mostly stem from the "simple, object oriented, and familiar" goal. As a simple language, Java's creators wanted a language that most developers could grasp without extensive training. To that end, they worked to make the language as similar to C++ as possible (familiar) without carrying over C++'s unnecessary complexity (simple). 
In the designers' opinion, multiple inheritance causes more problems and confusion than it solves. So they cut multiple inheritances from the language (just as they cut operator overloading). The designers' extensive C++ experience taught them that multiple inheritances just weren’t worth the headache. 
Note: For a discussion of the diamond problem, a classic multiple inheritance challenge, read Bill Venners's "Designing with Interfaces" (JavaWorld, December 1998) and Tony Sintes's "Java Diamonds Are Forever" (JavaWorld, March 2001). 

Instead, Java's designers chose to allow multiple interface inheritance through the use of interfaces, an idea borrowed from Objective C's protocols. Multiple interface inheritance allows an object to inherit many different method signatures with the caveat that the inheriting object must implement those inherited methods. 
Multiple interface inheritance still allows an object to inherit methods and to behave polymorphically on those methods. The inheriting object just doesn't get an implementation free ride. For an excellent discussion of interface inheritance, read Wm. Paul Rogers's "Reveal the Magic Behind Subtype Polymorphism" (JavaWorld, April 2001). 

#### Why multiple inheritances are not supported by Java/C#?  
Due to the concept of overridding Java doesn't support multiple inheritance.
We have the concept of Deadly Diamond of Death .
i.e. 
As we have an overridding concept in Java.
We know what overridding is where the method name including parameters return types should be same.
If mutliple inheritance is provided in java.
eg:  
```A<- B A-<C and now B C<-D``` 
We have a method viz. display() in A we are overriding that in B and C. If D extends that two classes then if I call the display() then there will be ambiguity. To call which version of display().
As we don’t have the concept of virtual functions what we have in c++.
This is the reason why we don’t have multiple inheritances in java.

When the multiple inheritance is allowed, means when a language allows the class to extend multiple classes, that leads to the ambiguity as to which class method to consider, when two of its parents have the same method signature. This is called diamond ring problem.

#### What are the types of Inheritance?  
There are five types of inheritance.
1. Single inheritance
2. Multilevel inheritance
3. Multiple inheritance
4. Hierarchical inheritance
5. Hybrid inheritance

We can take support for multiple inheritances also but with the help of Interface in Java/C#.

#### What is diamond problem/dreaded diamond in OOP languages?  
In object-oriented programming languages with multiple inheritance and knowledge organization, the diamond problem is an ambiguity that arises when two classes B and C inherit from A, and class D inherits from both B and C. If a method in D calls a method defined in A (and does not override the method), and B and C have overridden that method differently, then from which class does it inherit: B, or C?
For example, in the context of GUI software development, a class Button may inherit from both classes Rectangle (for appearance) and Clickable (for functionality/input handling), and classes Rectangle and Clickable both inherit from the Object class. Now if the equals method is called for a Button object and there is no such method in the Button class but there is an overridden equals method in both Rectangle and Clickable, which method should be eventually called?
It is called the "diamond problem" because of the shape of the class inheritance diagram in this situation. In this article, class A is at the top, both B and C separately beneath it, and D joins the two together at the bottom to form a diamond shape.
                 ![](https://github.com/jyotiprasadpal/useful-resources/blob/master/images/diamondring.png)

                                              A diamond class inheritance diagram.

```z = x + y; //x, y & z are ComplexNumber```   

But, if you don't have the operator overload for + operator what you should do to add them?? You have to repeat the implementation of the + operator several times, or put it in a method and call it several times.

#### What is operator overloading? What are the advantages of operator overloading?
It is one of the features of Object oriented programming which gives an extra ability to an operator to act on a User-defined operand(Objects).
Advantages/Uses of Operator Overloading:
* Extensability: An operator will act differently depending on the operands provided.
* Operator is not limited to work only with primitive Data Type.
* Makes code much more readable.

#### What is Method Overriding? How to override a function in C#?
Method overriding is a feature that allows you to invoke functions (that have the same signatures) that belong to different classes in the same hierarchy of inheritance using the base class reference. C# makes use of two keywords: virtual and overrides to accomplish Method overriding. Let's understand this through small examples.
```
//P1.cs 
class BC
{ 
public void Display() 
{ 
System.Console.WriteLine("BC::Display"); 
}
}
class DC : BC
{ 
new public void Display() 
{ 
System.Console.WriteLine("DC::Display"); 
}
}
class Demo
{ 
public static void 
Main() 
{ 
BC b; 
b = new BC(); 
b.Display();
}
}

Output : BC::Display  
```  

Use the override modifier to modify a method, a property, an indexer, or an event. An override method provides a new implementation of a member inherited from a base class. The method overridden by an override declaration is known as the overridden base method. The overridden base method must have the same signature as the override method.
You cannot override a non-virtual or static method. The overridden base method must be virtual, abstract, or override.

#### In which cases you use override and new base?  
Use the new modifier to explicitly hide a member inherited from a base class. To hide an inherited member, declare it in the derived class using the same name, and modify it with the new modifier. 
What is Method Overriding? How to override a function in C#?
Method overriding is a feature that allows to invoke functions (that have the same signatures) and that belong to different classes in the same hierarchy of inheritance using the base class reference. In C# it is done using keywords virtual and overrides. 
Use the override modifier to modify a method, a property, an indexer, or an event. An override method provides a new implementation of a member inherited from a base class. The method overridden by an override declaration is known as the overridden base method. The overridden base method must have the same signature as the override method. 

You cannot override a non-virtual or static method. The overridden base method must be virtual, abstract, or override. 

#### What is a sealed class?  
It is a class, which cannot be sub-classed. It is a good practice to mark your classes as sealed, if you do not intend them to be sub-classed. An error occurs if a sealed class is specified as the base class of another class. 
Some points to remember:   
* A class, which restricts inheritance for security reason is declared, sealed class.
* Sealed class is the last class in the hierarchy.
* Sealed class can be a derived class but can't be a base class.
* A sealed class cannot also be an abstract class. Because abstract class has to provide functionality and here we are restricting it to inherit.

#### How do you prevent a class from being inherited?  
Mark it as sealed.

#### Can you inherit from multiple base classes in C#?  
No. C# does not support multiple inheritances, so you cannot inherit from more than one base class. You can however, implement multiple interfaces.

#### Explain the implementation phase with respect to OOP?  
The design phase is followed by OOP, which is the implementation phase. OOP provides specifications for writing programs in a programming language. During the implementation phase, programming is done as per the requirements gathered during the analysis and design phases.

#### Give an example for object based programming language.  
Ada, VB, etc are examples for object based programming language.
What are the steps involved in message passing?
The following are the steps involved in message passing:
Creating classes, creating objects, and creating communication between objects.

#### Explain about message passing in object oriented programming?   
Message passing is a method by which an object sends data to another object or requests other object to invoke method. This is also known as interfacing. It acts like a messenger from one object to other object to convey specific instructions.

#### What is a class?  
Class is an entity which consists of member data and member functions which operate on the member data bound together.
A class is a template definition of the methods and variables for a particular kind of object. In other words, class is the blue print from which individual objects are created.

#### What is an object?
Objects are instances of classes. Class is a collection of similar kind of objects. When a class is created it doesn’t occupy any memory, but when instances of class is created i.e., when objects are created they occupy memory space.
Basically, an object is anything that is identifiable as a single material item. You can see around and find many objects like Camera, Monitor, Laptop, etc. In OOP perspective, an object is nothing but an instance of a class that contains real values instead of variables.

#### What is the difference between class, object and instance? Explain with real example. Is a telephone receiver set an object? If it is so, why?

#### In OO Programming, we often hear of terms like “Class”, “Object” and “Instance”; but what actually is a Class / Object / Instance? 
In short, an object is a software bundle of related state and behavior. A class is a blueprint or prototype from which objects are created. An instance is a single and unique unit of a class.
Example, we have a blueprint (class) represents student (object) with fields like name, age, course (class member). And we have 2 students here, Foo and Bob. So, Foo and Bob is 2 different instances of the class (Student class) that represent object (Student people).
Let me go into details…  

_Object_  
Real world objects shares 2 main characteristics, state and behavior. Human have state (name, age) and behavior (running, sleeping). Car have state (current speed, current gear) and state (applying brake, changing gear). Software objects are conceptually similar to real-world objects: they too consist of state and related behavior. An object stores its state in fields and exposes its behavior through methods.
Telephone receiver set is an object because it has behaviors like MakeCall(), ReceiveCall(), etc and attributes like color, size, etc.  

_Class_ 
Class is a “template” / “blueprint” that is used to create objects. Basically, a class will consist of field, static field, method, static method and constructor. Field is used to hold the state of the class (eg: name of Student object). Method is used to represent the behavior of the class (eg: how a Student object going to stand-up). Constructor is used to create a new Instance of the Class.  

_Instance_   
An instance is a unique copy of a Class that representing an Object. When a new instance of a class is created, the CLR will allocate a room of memory for that class instance.

#### How class and object are related to each other?  
An object is the instantiation of the class. Class is a collection of similar kind of objects. The class must have been created before one can create an object. Each object consists of: 
* identity (e.g. name) 
* state (variables, current conditions, information/data) 
* methods (operations, actions/processes that change state) 

#### What is an Abstract Class?  
A class that cannot be instantiated. An abstract class is a class that must be inherited and have the methods overridden. An abstract class is essentially a blueprint for a class without any implementation. 

#### When do you absolutely have to declare a class as abstract? 
1. When the class itself is inherited from an abstract class, but not all base abstract methods have been overridden.
2. When at least one of the methods in the class is abstract.

#### What is an interface class?
Interfaces, like classes, define a set of properties, methods, and events. But unlike classes, interfaces do not provide implementation. They are implemented by classes, and defined as separate entities from classes. 

#### Can you inherit multiple interfaces?
Yes. .NET does support multiple interfaces.

#### What happens if you inherit multiple interfaces and they have conflicting method names?
It’s up to you to implement the method inside your own class, so implementation is left entirely up to you. This might cause a problem on a higher-level scale if similarly named methods from different interfaces expect different data, but as far as compiler cares you’re okay.

#### What is the difference between a Class and an Interface?
In .Net/ C# a class can be defined to implement an interface and also it supports multiple implementations. When a class implements an interface, an object of such class can be encapsulated inside an interface. 
If MyLogger is a class, which implements ILogger, there we can write 
```ILogger log = new MyLogger();```

A class and an interface are two different types (conceptually). _Theoretically a class emphasis the idea of encapsulation, while an interface emphasis the idea of abstraction (by suppressing the details of the implementation)._ The two poses a clear separation from one to another. Therefore it is very difficult or rather impossible to have an effective meaningful comparison between the two, but it is very useful and also meaningful to have a comparison between an interface and an abstract class.

#### What’s the difference between an interface and abstract class?
In an interface class, all methods are abstract - there is no implementation. In an abstract class some methods can be concrete. In an interface class, no accessibility modifiers are allowed. An abstract class may have accessibility modifiers.
Interfaces vs. Abstract Classes		
Feature	Interface	Abstract class
Multiple inheritance	A class may implement several interfaces. 	A class may extend only one abstract class. 
Default implementation	An interface cannot provide any code at all, much less default code.	An abstract class can provide complete code, default code, and/or just stubs that have to be overridden.
Constants	Static final constants only, can use them without qualification in classes that implement the interface. On the other paw, these unqualified names pollute the namespace. You can use them and it is not obvious where they are coming from since the qualification is optional. 	Both instance and static constants are possible. Both static and instance intialiser code are also possible to compute the constants.
Third party convenience 	An interface implementation may be added to any existing third party class. 	A third party class must be rewritten to extend only from the abstract class.
is-a vs -able or can-do 	Interfaces are often used to describe the peripheral abilities of a class, not its central identity, e.g. an Automobile class might implement the Recyclable interface, which could apply to many otherwise totally unrelated objects. 	An abstract class defines the core identity of its descendants. If you defined a Dog abstract class then Damamation descendants are Dogs, they are not merely dogable. Implemented interfaces enumerate the general things a class can do, not the things a class is. 
Plug-in 	You can write a new replacement module for an interface that contains not one stick of code in common with the existing implementations. When you implement the interface, you start from scratch without any default implementation. You have to obtain your tools from other classes; nothing comes with the interface other than a few constants. This gives you freedom to implement a radically different internal design. 	You must use the abstract class as-is for the code base, with all its attendant baggage, good or bad. The abstract class author has imposed structure on you. Depending on the cleverness of the author of the abstract class, this may be good or bad. Another issue that's important is what I call "heterogeneous vs. homogeneous." If implementors/subclasses are homogeneous, tend towards an abstract base class. If they are heterogeneous, use an interface. (Now all I have to do is come up with a good definition of hetero/homogeneous in this context.) If the various objects are all of-a-kind, and share a common state and behavior, then tend towards a common base class. If all they share is a set of method signatures, then tend towards an interface.
Homogeneity 	If all the various implementations share is the method signatures, then an interface works best. 	If the various implementations are all of a kind and share a common status and behavior, usually an abstract class works best.
Maintenance 	If your client code talks only in terms of an interface, you can easily change the concrete implementation behind it, using a factory method. 	Just like an interface, if your client code talks only in terms of an abstract class, you can easily change the concrete implementation behind it, using a factory method.
Speed 	Slow, requires extra indirection to find the corresponding method in the actual class. Modern JVMs are discovering ways to reduce this speed penalty. 	Fast
Terseness 	The constant declarations in an interface are all presumed public static final, so you may leave that part out. You can't call any methods to compute the initial values of your constants. You need not declare individual methods of an interface abstract. They are all presumed so.	You can put shared code into an abstract class, where you cannot into an interface. If interfaces want to share code, you will have to write other bubblegum to arrange that. You may use methods to compute the initial values of your constants and variables, both instance and static. You must declare all the individual methods of an abstract class abstract.
Adding functionality 	If you add a new method to an interface, you must track down all implementations of that interface in the universe and provide them with a concrete implementation of that method.	If you add a new method to an abstract class, you have the option of providing a default implementation of it. Then all existing code will continue to work without change.

#### In which Scenario you will go for Interface or Abstract Class?
The choice of whether to design your functionality as an interface or an abstract class can sometimes be a difficult one. An abstract class is a class that cannot be instantiated, but must be inherited from. An abstract class may be fully implemented, but is more usually partially implemented or not implemented at all, thereby encapsulating common functionality for inherited classes. 

An interface, by contrast, is a totally abstract set of members that can be thought of as defining a contract for conduct. The implementation of an interface is left completely to the developer. 
The answer isn't always clear-cut. Use abstract classes and interfaces in combination to optimize your design trade-offs.  Here are some guidelines that might help you:

• IS-A vs. CAN-DO relationship A type can inherit only one implementation. If the
derived type can't claim an IS-A relationship with the base type, don't use a base type;
use an interface. Interfaces imply a CAN-DO relationship. If the CAN-DO functionality
appears to belong with various object types, use an interface. For example, a type can
convert instances of itself to another type (`IConvertible`), a type can serialize an
instance of itself (`ISerializable`) , etc. Note that value types must be derived from
`System.ValueType`, and therefore, they cannot be derived from an arbitrary base class.
In this case, you must use a CAN-DO relationship and define an interface. .NET value types can implement interfaces. Thus, primitives—such as Int32— can implement the IComparable interface, for example, making them comparable.
If the functionality you are creating will be useful across a wide range of disparate objects, use an interface. Abstract classes should be used primarily for objects that are closely related, whereas interfaces are best suited for providing common functionality to unrelated classes.

_Examples from FCL:_  
In the FCL, the classes related to streaming data use an implementation inheritance design.
The System.IO.Stream class is the abstract base class. It provides a bunch of methods, such
as Read and Write. Other classes—`System.IO.FileStream, System.IO.MemoryStream,`
`and System.Net.Sockets.NetworkStream`—are derived from `Stream`. Microsoft chose an IS-A
relationship between each of these three classes and the Stream class because it made implementing
the concrete classes easier. For example, the derived classes need to implement only synchronous I/O operations; they inherit the ability to perform asynchronous I/O operations from the Stream base class. 

Admittedly, choosing to use inheritance for the stream classes isn't entirely clear-cut; the Stream base class actually provides very little implementation. However, if you consider the Microsoft Windows Forms control classes, in which `Button, CheckBox, ListBox`, and all of the other controls are derived from System.Windows.Forms.Control, it's easy to imagine all of the code that Control implements, which the various control classes simply inherit to function correctly.

By contrast, Microsoft designed the FCL collections to be interface based. The System.Collections.Generic namespace defines several collection-related interfaces:  
`IEnumerable<T>, ICol lect ion<T>, IList<T>, and IDictionary<TKey, TValue>`.
Then Microsoft provided a number of classes, such as `List<T>, Dictionary<TKey, TValue>,`
`Queue<T>, Stack<T>`, and so on, that implement combinations of these interfaces. Here the
designers chose a CAN-DO relationship between the classes and the interfaces because the
implementations of these various collection classes are radically different from one another.
In other words, there isn't a lot of sharable code between a `List<T>, a Dictionary<TKey,`
`TValue>, and a Queue<T>`.

* Design flexibility and Ease of use  
If you want to provide common, implemented functionality among all implementations of your component, use an abstract class. Abstract classes allow you to partially implement your class, whereas interfaces contain no implementation for any members. In case of Abstract class we can define COMMON functionalities in super class and those can be used in the derived class where as in Interface we can’t do that. ( this i would say as advantage of abstract class). This helps to reuse code. It's generally easier for you as a developer to define a new type derived from a base type than to implement all of the methods of an interface. The base type can provide a lot of functionality, so the derived type probably needs only relatively small modifications to its behavior. If you supply an interface, the new type must implement all of the members. 
When creating a standalone project which can be changed at will, use an interface in preference to an abstract class; because, it offers more design flexibility. Interfaces offer more design flexibility; precisely because, they can be implemented by any class regardless of its type hierarchy. In case of Interface the derived class can implement any number of interface but restricted to extend only one abstract class (this i would say as advantage of Interface)  

_Example_  
The `System.IO.Stream` class is the abstract base class. It provides a bunch of methods, such
as Read and Write. Other classes—`System.IO.FileStream, System.IO.MemoryStream,`
`and System.Net.Sockets.NetworkStream`—are derived from `Stream`. The subclasses make use of the common methods available in superclass.  

* Versioning/Adding functionality If you add a method to the base type, the derived type inherits the new method's default implementation for free. If additional functionality is needed in derived classes, it can be added to the base class without breaking code. This simplifies versioning. An abstract class can be extended by adding new non-abstract methods with default implementations. Also, a convenience method is easily added to an abstract class. 

In fact, the user's source code doesn't even have to be recompiled. Adding a new member to an interface forces the inheritor of the interface to change its source code and recompile. This means that an interface cannot be modified without breaking its contract with the classes which implement it. Once an interface has been shipped, its member set is permanently fixed. An API based on interfaces can only be extended by adding new interfaces. 
If interfaces are poorly designed and have to change or not easy to implement we will not receive the benefits of using them and all they achieve is to make our code more complex.  We need to think out the interfaces very carefully at design time before getting too far into the implementation because once they are implemented and made available to other resources they should not change.

If you anticipate creating multiple versions of your component, create an abstract class. Abstract classes provide a simple and easy way to version your components. By updating the base class, all inheriting classes are automatically updated with the change. Interfaces, on the other hand, cannot be changed once created. If a new version of an interface is required, you must create a whole new interface.  

_Example_   
If we consider interface `IDisposable `from FCL, it has Dispose() method. The client of this interface implements this interface in .NET 2.0. Now, in case, it is thought to provide extra capabilities to this interface in future versions of .NET. If a new member is introduced, the existing client code implementing this interface would fail. The client code has to implement all members of this changed interface. This also requires code to be recompiled. The solution to this problem would be to create a new interface say _IDisposable_v2_.    
``` 
IDisposable_v2: IDisposable
{
//new member
}
``` 
This would ensure that existing client code does not break. But this kind of solution is difficult to maintain with multiple versions of interface. This is a drawback with interface design. Extra care should be taken while designing interface to ensure interface is not changed in future. If there is a small chance that interface would be required to be changed, go with abstract class.   

* Consistent implementation No matter how well an interface contract is documented, it's very unlikely that everyone will implement the contract 100 percent correctly. In fact, COM suffers from this very problem, which is why some COM objects work correctly only with Microsoft Office Word or with Microsoft Internet Explorer. By providing a base type with a good default implementation, you start off using a type that works and is well tested; you can then modify parts that need modification.

#### Can we create a Java/C# class inside an interface? 
Yes, classes can be declared inside interfaces. This technique is sometimes used where the class is a constant type, return value or method argument in the interface. When a class is closely associated with the use of an interface it is convenient to declare it in the same compilation unit. This proximity also helps ensure that implementation changes to either are mutually compatible. 
A class defined inside an interface is implicitly public static and operates as a top level class. The static modifier does not have the same effect on a nested class as it does with class variables and methods. The example below shows the definition of a StoreProcessor interface with nested StorageUnit class which is used in the two interface methods. 

#### Can an interface extend an abstract class? 
In Java/C# an interface cannot extend an abstract class. An interface may only extend a super-interface. And an abstract class may implement an interface. It may help to think of interfaces and classes as separate lines of inheritance that only come together when a class implements an interface, the relationship cannot be reversed. 

#### What is Marker Interface in .Net? How can I implement in Dot Net? What is the exact use of this? If possible please explain with an example.
Marker interfaces as the name suggests, doesn’t have anything in it, just used to mark a class. 

If you have worked with asp.net, you might have used IRequiredSessionState. This has no member, just acts as a Marker interface. 

#### In .NET we use Marker Interface using Attributes. 
Is it recommended to use Marker Interface?
CONSIDER defining an interface if you need to support its functionality on types that already inherit from some other type. 
AVOID using marker interfaces (interfaces with no members). 
If you need to mark a class as having a specific characteristic (marker), in general, use a custom attribute rather than an interface.   
``` 
// Avoid
public interface IImmutable {} // empty interface
public class Key: IImmutable {
   ...
}
//Do
[Immutable]
public class Key {
   ...
}
``` 
Methods can be implemented to reject parameters that are not marked with a specific attribute as follows:  
``` 
public void Add(Key key, object value){
  if(!key.GetType().IsDefined(typeof(ImmutableAttribute), false)){
    throw new ArgumentException("The parameter must be immutable","key");
  } 
}
RICO MARIANI 
``` 
Of course any kind of marking like this has a cost. Attribute testing is a lot more costly than type checking. You might find that it's necessary to use the marker interface approach for performance reasons—measure and see. My own experience is that true markers (with no members) don't come up very often. Most of the time, you need a no- kidding-around interface with actual functionality to do the job, in which case there is no choice to make. 
The problem with this approach is that the check for the custom attribute can occur only at runtime. Sometimes, it is very important that the check for the marker be done at compile-time. For example, a method that can serialize objects of any type might be more concerned with verifying the presence of the marker than with type verification at compile-time. Using marker interfaces might be acceptable in such situations. The following example illustrates this design approach:  
``` 
public interface ITextSerializable {} // empty interface
public void Serialize(ITextSerializable item){
   // use reflection to serialize all public properties
   ...
}
```  

#### DO provide at least one type that is an implementation of an interface. 
This helps to validate the design of the interface. For example, `System.Collections.ArrayList` is an implementation of the `System.Collections.IList` interface. 
DO provide at least one API consuming each interface you define (a method taking the interface as a parameter or a property typed as the interface). 
This helps to validate the interface design. For example, `List<T>.Sort` consumes `IComparer<T>` interface. 
DO NOT add members to an interface that has previously shipped. 
Doing so would break implementations of the interface. You should create a new interface to avoid versioning problems. 
Except for the situations described in these guidelines, you should, in general, choose classes rather than interfaces in designing managed code reusable libraries. 

#### How we can use a class defined inside an interface? or Why we define a class inside an interface? 
A class is defined inside an interface to bind the interface to a TYPE. 
A small but nonsense example:  
```
interface employee{ 
    class Role{ 
          public String rollname; 
          public int Role id; 
          public Object person; 
     } 
    Role getRole(); 
    // other methods 
} 
``` 
In the above interface you are binding the Role type strongly to the employee interface (employee.Role). 
Another usage than those linked by Eric P: defining a default/no-op implementation of the interface. 
```
interface IEmployee 
{ 
 
    void workHard ();   
    void procrastinate (); 
 
    class DefaultEmployee implements IEmployee  
    { 
        void workHard () { procrastinate(); }; 
        void procrastinate () {}; 
    } 
 
} 
``` 
Yet, another sample — implementation of Null Object Pattern: 
```
interface IFoo 
{ 
    void doFoo(); 
    IFoo NULL_FOO = new NullFoo(); 
 
    final class NullFoo implements IFoo 
    { 
        public void doFoo () {}; 
        private NullFoo ()      {}; 
    } 
} 
  
... 
IFoo foo = IFoo.NULL_FOO; 
... 
bar.addFooListener (foo); 
... 
```  

#### Which of the following are true about the class defined inside an interface  
1. it is not possible in the java Laungage.  
2. The class is always public.  
3. The class is always static.  
4. the class methods cannot call the methods declared in the interface.  
5. the class methods can call only the static methods declared in the interface.  

You should know this first regarding nested classes in an interface:

You can put the definition of a class inside the definition of an interface. The calss will be an inner class to the interface. An inner class to an interface will be static and public by default. The code structure would be like this : 
```
interface Port {   
//Methods & constants declared in the interface...   
class Info {   
//Definition of the class...   
}   
}  
``` 
This declares the interface Port with an inner class Info. Objects of the inner class would be of type Port.Info. You might create one with a statement like this: 

`Port.Info info = new Port.Info();`

A class that implements the interface would have no direct connection with the inner class to the interface- it would just need to implements the methods declared by the interface, but it is highly likely it would make use of objects of the inner class.

On behalf of above description: Answer 2,3,4 are correct. 5 is incorrect because interface methods can't be static.

#### List the areas of applications of object oriented programming?
The following are few areas of applications of object oriented programming:
* CAD/CAM systems  
* Office automation and decision support systems  
* Object oriented databases  
* Real time systems  
* Simulation and modeling.  

#### How does a class provide data hiding?
Data hiding is provided by a class by the use of visibility label private which allows only the member functions to access the data declared as private.
What does member functions represent?
Member functions of a class represent the behavior of a class.

Can we call a base class method without creating instance?
 Yep. But .. 

* Its possible If its a static method.   
* Its possible by inheriting from that class also.   
* Its possible from derived classes using base keyword.   

#### Default Access modifiers in C#?
An enum has default modifier as public 

A class has default modifiers as private. It can declare members (methods etc) with following access modifiers: 
* public  
* protected  
* internal  
* private  
* protected internal  

An interface has default modifier as public 

A struct has default modifier as private and it can declare its members (methods etc) with following access modifiers: 
public, internal , private  

#### What is Protected Internal access modifier in C#?
Protected Internal is a access modifiers for the members (methods or functions) ie. you can't declare a class as protected internal explicitly. The members access is limited to the current assembly or types derived from the containing class. 

Protected Internal means the method is accessible by anything that can access the protected method UNION with anything that can access the internal method. 

#### What is Internal access modifier in C#? 
 The internal keyword is an access modifier for types and type members ie. we can declare a class as internal or its member as internal. Internal members are accessible only within files in the same assembly (.dll). In other words, access is limited exclusively to classes defined within the current project assembly. 

For more details see http://msdn.microsoft.com/en-us/library/7c5ka91b(VS.71).aspx 

#### What is Private access modifier in C#?  
The private keyword is a member access modifier ie. we can't explicitly declare a class as Private, however if do not specify any access modifier to the class, its scope will be assumed as Private. Private access is the least permissive access level of all access modifiers. 

Private members are accessible only within the body of the class or the struct in which they are declared. This is the default access modifier for the class declaration.  

#### What is Public access modifier in C#?  
 The public keyword is an access modifier for types and type members ie. we can declare a class or its member (functions or methods) as Public. There are no restrictions on accessing public members.  

#### What is Protected access modifier in C#?
 The protected keyword is a member access modifier. It can only be used in a declaring a function or method not in the class ie. a class can't be declared as protected class. 

A protected member is accessible from within the class in which it is declared, and from within any class derived from the class that declare this member. In other words access is limited to within the class definition and any class that inherits from the class 

A protected member of a base class is accessible in a derived class only if the access takes place through the derived class type. 

#### Can we specify the access modifier for explicitly implemented interface method?  
 No, we can't specify the access modifier for the explicitly implemented interface method. By default its scope will be internal. 

#### What is pure virtual function?  
When you define only function prototype in a base class without and do the complete implementation in derived class. This base class is called abstract class and client won’t able to instantiate an object using this base class. 

A pure virtual function is a function that must be overridden in a derived class and need not be defined. A virtual function is declared to be "pure" using the curious "=0" 
syntax:  
``` 
class Base { 
public: 
void f1(); // not virtual 
virtual void f2(); // virtual, not pure 
virtual void f3() = 0; // pure virtual 
}; 
```

#### What is an Interface?
 An interface is a contract & defines the requisite behavior of generalization of types. 

An interface mandates a set of behavior, but not the implementation. Interface must be inherited. We can't create an instance of an interface. 

An interface is an array of related function that must be implemented in derived type. Members of an interface are implicitly public & abstract. 

An interface can inherit from another interface. 

#### What is sealed modifiers?
Sealed types cannot be inherited & are concrete. 
Sealed modifiers can also be applied to instance methods, properties, events & indexes. It can't be applied to static members. 

Sealed members are allowed in sealed and non-sealed classes. 

#### What is Abstract Class?
 Abstract class exists extensively for inheritance. We can't create an instance of an abstract class. Abstract type must be inherited. 

Static, Value Types & interface doesn't support abstract modifiers. 

Static members cannot be abstract. Classes with abstract member must also be abstract. 

#### Can Struct be inherited?
 No, Struct can't be inherited as this is implicitly sealed. 

#### What is Virtual method?
Virtual Method has implementation & provide the derived class with the option to override it. 

#### What is Abstract method?
Abstract method doesn't
?
The anlaysis or the object oriented analysis phase considers the system as a solution to a problem in its environment or domain. Developer concentrates on obtaining as much information as possible about the problem. Critical requirements needs to be identified.

#### Explain about the Design Phase?
In the design phase, the developers of the system document their understanding of the system. Design generates the blue print of the system that is to be implemented. The first step in creating an object oriented design is the identification of classes and their relationships.
The Object-Oriented Paradigm provide the implementation & forces the derived class to override the method.   

#### Explain about the analysis phase

#### Describe the basic approach used in functional decomposition. 
Functional decomposition is the approach to analysis that breaks down (decomposes) a problem into its functional parts without too much concern for global requirements and future modifications.  

#### What are three reasons that cause requirements to change? 
The user's understanding of what they need and what is possible grows and changes as they discuss the problem with analysts. The developer's understanding of what is possible and what is needed evolves as they become familiar with the domain and with the software. The technical environment evolves, forcing changes in how to implement.
I advocate thinking about responsibilities rather than functions. What is meant by this? Give an example. 
Rather than thinking first about how something is done (functions), the analyst should focus on what the routine is responsible for doing - how it does it does not matter. The control program is much simpler in this case.
Define "coupling" and "cohesion". What is "tight" coupling? 
Cohesion is how strongly the internal operations of a routine are related to each other. Coupling is how strongly a routine is dependent upon other routines.

#### A class is a complete definition of the behavior of an object. What three aspects of an object does it describe? 
The three elements of a class are: the data elements, the methods, the interfaces (ways that data and methods can be accessed). (p. 17)

#### Define encapsulation. Give one example of encapsulation of behavior. 
Any kind of hiding. Both data and behavior may be encapsulated. (p. 21)

#### What are the three perspectives for looking at objects? 
Conceptual: the high-level concepts in a system (concepts, not software). At the conceptual level, an object is a set of responsibilities. 
Specification: the interfaces between things in the software (software, not code). At the specification level, an object is a set of methods. 
Implementation: how an individual routine works (code). At the implementation level, an object is code and data. (p. 13, 15-16) 
Interpretations

#### Sometimes, programmers use "modules" to isolate portions of code. Is this an effective way to deal with changes in requirements? Why or why not? 
Changes to one function or routine can have impacts on other routines. Usually, routines are not independent (p. 10). 

#### It is too limited to define an abstract class as a class that does not get instantiated. Why is this definition too limited? What is a better (or at least alternative) way to think about abstract classes? 
It is too limited because it only talks in terms of its implementation: what the abstract class does and how it is treated as software. It does not describe why I would want to use an abstract class: the motivation for it and how to think about it. It ignores the "conceptual perspective" of objects that analysts need to keep in mind as they work with users to understand problems. At the conceptual level, an abstract class is a placeholder for a set of classes. It gives a way to assign a name or label to a set of classes so that I can interact with them as a whole without getting trapped by the details. (p. 19)

#### How does encapsulation of behavior help to limit the impact of changes in requirements? How does it save programmers from unintended side effects? 
It makes the control program much less complicated since it does not have to be responsible for as much. It limits the impact that changes to the internals of an object can have on the rest of the application. (p. 24)

#### How do interfaces help to protect objects from changes that are made to other objects? 
Interfaces define the only ways that those external objects can communicate with the object. It protects me from side effects because I know what is coming into the system.
A classroom is used to describe objects in a system. Describe this classroom from the conceptual perspective. 
The classroom contains students who are responsible for their own behaviors: how to move from here to there, how to go from class to class. It contains a teacher who tells students where to go. 
Opinions and Applications  

#### Changing requirements is one of the greatest challenges faced by systems developers. Give one example from your own experience where this has been true.  

#### There is a fundamental weakness in functional decomposition when it comes to changes in requirements. Do you agree? Why or why not?  

#### What do you think is the best way to deal with changing requirements?

