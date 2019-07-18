To create programs that accept input from a user you can use System.in which refers to the standard input device (normally the keyboard).The System.in object is not as flexible; it is designed to read only bytes.That’s a problem, because you often want to accept data of other types. Fortunately, the designers of Java have created a class named Scanner that makes stem.in  more flexible.   
   
To create a Scanner object and connect it to the System.in object  you write a statement similar to the following:
Scanner inputDevice = new Scanner(System.in);    
statement to the left of the assignment operator. Scanner inputDevice declares an object of type Scanner.    
statement to the right of the assignment operator.a Scanner object that is connected to the System.in property.  
The Scanner class contains methods that retrieve values from an input device. Each retrieved value is a token, which is a   set of characters that is separated from the next set by whitespace. import java.util.Scanner;. This statement imports the
package necessary to use the Scanner class.    

Method            | Description 
------------------|----------------
nextDouble()      |Retrieves input as a double 
nextInt()         |Retrieves input as an int
nextLine()        | Retrieves the next line of data and returns it as a String
next()            |Retrieves the next complete token as a String
nextShort()       | Retrieves input as a short
nextByte()        |Retrieves input as a byte
nextFloat()       | Retrieves input as a float. Note that when you enter an input value that will be stored as a float, you do not type an F. The F is used only with constants coded within a program.  
nextLong()        |Retrieves input as a long. Note that when you enter an input value that will be stored as a long, you do not type an L. The L is used only with constants coded within a program.  

  
Note: The Scanner class does not contain a nextChar() method. To retrieve a single character from the keyboard, you can   use the nextLine() method and then use the charAt() method.learn more details chapter Characters.
