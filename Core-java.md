1)What is the most important feature of Java?    
 Ans:-Java is a platform independent language.      
  
2)What do you mean by platform independence?     
Ans:-Whenever, a program is written in JAVA, the javac compiles it.As result of the JAVA compiler is the .class file or the bytecode file created and it is not the machine native code.The bytecode generated is a non-executable code and needs an interpreter to execute on a machine. This interpreter is the JVM and thus the Bytecode is executed by the JVM. In the case of Java, it is the  Bytecode that makes it platform independent.       
  
3)What is a JVM?    
Ans:-JVM is Java Virtual Machine which is a run time environment for the compiled java class files.     
  
4)Are JVM's platform independent?   
Ans:-JVM's are not platform independent.Because JVM is designed for different OS and byte code is able to run on different OS        

5)What is the difference between a JDK and a JVM?   
Ans:-JDK is Java Development Kit which is for development purpose and it includes execution environment also. But JVM is purely a run time environment for the compiled java class files and hence you will not be able to compile your source files using a JVM.      
  
6)What is a pointer and does Java support pointers?    
Ans:-Pointer is a reference handle to a memory location. Improper handling of [pointers leads to memory leaks and reliability issues](https://developer.ibm.com/articles/au-toughgame/) hence Java doesn't support the usage of pointers.     
  
7)What is the base class of all classes?   
Ans:- java.lang.Object   

8)Does Java support multiple inheritance?  
Ans:-No because it leads to overiding of methods when both extended class have a same method name.      

9)Is Java a pure object oriented language?  
Ans:-Java uses primitive data types and hence is not a pure object oriented language.      
  
10) Are arrays primitive data types?    
Ans:-No, arrays are not primitive datatypes . They are container objects which are created dynamically.          

11)What is difference between Path and Classpath?   
Ans:-Path and Classpath are operating system level environment variales. Path is used define where the system can find the executables(.exe) files and classpath is used to specify the location .class files.   

What are local variables?   
Local varaiables are those which are declared within a block of code like methods.     
 
What are instance variables?  
Instance variables are those which are defined at the class level. Instance variables need not be initialized before using them as they are automatically initialized to their default values.   

How to define a constant variable in Java?   
The variable should be declared as static and final. So only one copy of the variable exists for all instances of the class and the value can't be changed also.   

Should a main() method be compulsorily declared in all java classes?   
No not required. main() method should be defined only If you try to execute a Java class, the JVM will look for a main method to invoke it.       

What is the return type of the main() method?   
Main() method doesn't return anything hence declared void.      

Why is the main() method declared static?   
main() method is called by the JVM even before the instantiation of the class hence it is declared as static.   
 
What is the arguement of main() method?   
main() method accepts an array of String object as arguement.  
  
Can a main() method be overloaded?   
Yes. You can have any number of main() methods with different method signature and implementation in the class.  

Can a main() method be declared final?    
Yes. But when we use inheritance concept. we cannot declare the main method as final. if it is parent class.   

Does the order of public and static declaration matter in main() method?  
No. It doesn't matter but void should always come before main().  
   
Can a source file contain more than one class declaration?  
Yes a single source file can contain any number of Class declarations but only one of the class can be declared as public.   
 
What is a package?  
Package is a collection of related classes and interfaces. package declaration should be first statement in a java class.   
  
Which package is imported by default?  
java.lang package is imported by default even without a package declaration.   

Can a class declared as private be accessed outside it's package?   
Not possible.  

Can a class be declared as protected?   
The protected access modifier cannot be applied to class and interfaces. Methods, fields can be declared protected, however methods and fields in a interface cannot be declared protected.   

What is the access scope of a protected method?  
A protected method can be accessed by the classes within the same package or by the subclasses of the class in any package.  
 
What is the purpose of declaring a variable as final?  
A final variable's value can't be changed. final variables should be initialized before using them.   
   
What is the impact of declaring a method as final?  
A method declared as final can't be overridden. A sub-class can't have the same method signature with a different implementation.      

I don't want my class to be inherited by any other class. What should i do?   
You should declared your class as final. But you can't define your class as final, if it is an abstract class. A class declared as final can't be extended by any other class.   
    
Can you give few examples of final classes defined in Java API?    
java.lang.String, java.lang.Math are final classes.     
  
How is final different from finally and finalize()?   
final is a modifier which can be applied to a class or a method or a variable. final class can't be inherited, final method can't be overridden and final variable can't be changed.   
finalize() is a method of Object class which will be executed by the JVM just before garbage collecting object to give a final chance for resource releasing activity.   
finally is an exception handling code section which gets executed whether an exception is raised or not by the try block code segment.  

   
Can a class be declared as static?   
We can not declare top level class as static, but only inner class can be declared static.    


When will you define a method as static?  
When a method needs to be accessed even before the creation of the object of the class then we should declare the method as static.  
  
What are the restriction imposed on a static method or a static block of code?  
Static method can call only other static methods and static variables defined in the class. A static method should not refer to instance variables without creating an instance and cannot use "this" operator to refer the instance.  

I want to print "Hello" even before main() is executed. How will you archive that?      
Print the statement inside a static block of code. Static blocks get executed when the class gets loaded into the memory and even before the creation of an object.   
   
What is the importance of static variable?  
static variables are class level variables where all objects of the class refer to the same variable. If one object changes the value then the change gets reflected in all the objects.   
  
Can we declare a static variable inside a method?  
Static variables are class level variables and they can't be declared inside a method. If declared, the class will not compile.        
 
What is an Abstract Class and what is it's purpose?   
A Class which doesn't provide complete implementation is defined as an abstract class.The purpose of abstract classes is to function as base classes which can be extended by sub classes to create a full implementation.   

Can a abstract class be declared final?  
Not possible. An abstract class without being inherited is of no use and hence will result in compile time error.  
  
What is use of a abstract variable?  
Variables can't be declared as abstract. only classes and methods can be declared as abstract.  

 Can you create an object of an abstract class?  
Not possible. Abstract classes can't be instantiated.  

 Can a abstract class be defined without any abstract methods?  
Yes it's possible. This is basically to avoid instance creation of the class.   
 
Class C implements Interface I containing method m1 and m2 declarations. Class C has provided implementation for method m2. Can i create an object of Class C?   
No not possible. Class C should provide implementation for all the methods in the Interface I. Since Class C didn't provide implementation for m1 method, it has to be declared as abstract. Abstract classes can't be instantiated. 
     
Can a method inside a Interface be declared as final?   
No not possible. Doing so will result in compilation error. public and abstract are the only applicable modifiers for method declaration in an interface.
   
  
Can an Interface implement another Interface?  
Interfaces doesn't provide implementation hence a interface cannot implement another interface.   
 
Can an Interface extend another Interface?  
Yes an Interface can inherit another Interface, for that matter an Interface can extend more than one Interface.  

Can a Class extend more than one Class?  
Not possible. A Class can extend only one class but can implement any number of Interfaces.  

 Why is an Interface be able to extend more than one Interface but a Class can't extend more than one Class?    
Basically Java doesn't allow multiple inheritance, so a Class is restricted to extend only one Class. But an Interface is a pure abstraction model and doesn't have inheritance hierarchy like classes So an Interface is allowed to extend more than one Interface.    
  
Can an Interface be final?   
Not possible. Doing so so will result in compilation error.  
  
Can a class be defined inside an Interface?  
Yes it's possible.     


Can an Interface be defined inside a class?    
Yes it's possible.  
 
What is a Marker Interface?   
 Marker Interface in java is an interface with no fields or methods within it. It is used to convey to the JVM that the class implementing an interface of this category will have some special behavior. Hence, an empty interface in java is called a marker interface.   

Which object oriented Concept is achieved by using overloading and overriding?   
Polymorphism 

Why does Java not support operator overloading?  
 because it's just a choice made by its creators who wanted to keep the language more simple .Operator overloading makes the code very difficult to read and maintain.  
  
Can we define private and protected modifiers for variables in interfaces?  
No.   

What is Externalizable?   
Externalizable is an Interface that extends Serializable Interface. And sends data into Streams in Compressed Format. It has two methods, writeExternal(ObjectOuput out) and readExternal(ObjectInput in)    

What modifiers are allowed for methods in an Interface?   
Only public and abstract modifiers are allowed for methods in interfaces.   

What is a local, member and a class variable?      
Variables declared within a method are "local" variables.   
Variables declared within the class i.e not within any methods are "member" variables    
Variables declared within the class i.e not within any methods and are defined as "static" are class variables.    

What is an abstract method?   
An abstract method is a method whose implementation is deferred to a subclass.    
  
What value does read() return when it has reached the end of a file?    
The read() method returns -1 when it has reached the end of a file.   

Can a Byte [object be cas](http://www.w3processing.com/index.php?subMenuLoad=java/oop/ObjectCasting.php)t to a double value?     
No, an object cannot be cast to a primitive value.       

What is the difference between a static and a non-static inner class?   
A non-static inner class may have object instances that are associated with instances of the class's outer class. A static inner class does not have any object instances.   

What is an object's lock and which object's have locks?    
An object's lock is a mechanism that is used by multiple threads to obtain synchronized access to the object. A thread may execute a synchronized method of an object only after it has acquired the object's lock. All objects and classes have locks. A class's lock is acquired on the class's Class object.   

What is the % operator?
It is referred to as the modulo or remainder operator.     

When can an object reference be cast to an interface reference?
An object reference be cast to an interface reference when the object implements the referenced interface.  

Which class is extended by all other classes?    
The Object class is extended by all other classes.    

Which non-Unicode letter characters may be used as the first character of an identifier?    
The non-Unicode letter characters $ and _ may appear as the first character of an identifier    

What restrictions are placed on method overloading?    
Two methods may not have the same name and argument list but different return types.   

What is casting?   
There are two types of casting, casting between primitive numeric types and casting between object references. Casting between numeric types is used to convert larger values, such as double values, to smaller values, such as byte values. Casting between object references is used to refer to an object by a compatible class, interface, or array type reference.   
 
If a variable is declared as private, where may the variable be accessed?   
A private variable may only be accessed within the class in which it is declared.   

What is Downcasting ?   
Downcasting is assigning parent class reference object to the sub class which is not allowed in Java.However, if you do downcasting, there will not be any compiler error. But, there will be runtime exception java.lang.ClassCastException. 

   
What modifiers may be used with an inner class that is a member of an outer class?    
A (non-local) inner class may be declared as public, protected, private, static, final, or abstract.   

How many bits are used to represent Unicode, ASCII, UTF-16, and UTF-8 characters?   
Unicode requires 16 bits and ASCII require 7 bits Although the ASCII character set uses only 7 bits, it is usually represented as 8 bits.     
Unicode Transformation Format UTF-8 represents characters using 8, 16, and 18 bit patterns.    
Unicode Transformation FormatUTF-16 uses 16-bit and larger bit patterns.   

What restrictions are placed on the location of a package statement within a source code file?    
A package statement must appear as the first line in a source code file (excluding blank lines and comments).   

What is a native method?   
A native method is a method that is implemented in a language other than Java.   
 
What are order of precedence and  associativity, and how are they used?    
Order of precedence determines the order in which operators are evaluated in expressions. Associatity determines whether an expression is evaluated left-to-right or right-to-left.      

Can an anonymous class be declared as implementing an interface and extending a class?    
An anonymous class may implement an interface or extend a super class, but may not be declared to do both.   

What is the range of the char type?   
The range of the char type is 0 to 216 - 1 (i.e. 0 to 65535.)   

What is the range of the short type?   
The range of the short type is -(215)  to 215 - 1. (i.e. -32,768 to 32,767)   

