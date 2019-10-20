1)What is the most important feature of Java?    
 Ans:-Java is a platform independent language.      
  
2)What do you mean by platform independence?     
Ans:-Whenever, a program is written in JAVA, the javac compiles it.As result of the JAVA compiler is the .class file or the bytecode and not the machine native code.The bytecode generated is a non-executable code and needs an interpreter to execute on a machine. This interpreter is the JVM and thus the Bytecode is executed by the JVM.In the case of Java, it is the  Bytecode that makes it platform independent.       
  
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

