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