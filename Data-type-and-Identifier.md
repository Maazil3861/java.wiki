Default value of data type  
byte, short, int 0   

long 0L  

float 0.0f   

double 0.0d   

char ‘\u0000’   

String null  

boolean false  
What are the primitive data types in Java ?   
There are eight primitive data types.   

byte.  
short.   
int.   
long.   
float.   
double.   
boolean.  
char.       
Is Java primitive data type stored on stack or heap?   
Local variables are stored on stack while instance and static variables are stored on the heap.   
What is the default value of local variables in Java?   
There is no default value for local variables.   
class CHAR{    
char ch;  // It is declare outside of method because it is access by class object. Compiletime  error cannot find sysmbol.     
public static void main(String args[]){    
		 
	char ch1='\0';       
	char ch2='\u0000';        
	
	CHAR obj = new CHAR() ;     
	
	System.out.println(obj.ch);    
	System.out.println(ch1);    
	System.out.println(ch2);     
	System.out.println(obj.ch==ch1);    
	System.out.println(obj.ch==ch2);   
	System.out.println(ch1==ch2);   
}  
}          
 What is the numerical range of a char in Java?     
 0 to 65535      
Character data type cannot store following value.     
A. Digit   
B. Letter   
C. Special Character   
D. String   
Ans:D    
What will be the output of the program?   
class CHAR { 

public static void main(String args[]){
	char ch;	
	
       System.out.println("Hello"); 
	System.out.println(ch);
}
}
A. 0   
B. garbage value  
C. compiler error   
D. runtime erro  
ANS: C .Because local variable value is not initialize and its is access. But if you not declare the local value and not access the local value then this program is run and Hello is display.    
class Tuesday13F { 
What will be the output of the program?   
public static void main(String args[]){
	for(int i=1;0;i++){	 
	
	System.out.println("Hello"); 
	}
}
}    
A. Hello  
B. Empty Output  
C. Compiler error  
D. Runtime error   
ANS: C .Because in for loop required boolean and found int.    
In place of zero take false then it give unrechable statement and if write true then infinite loop.    
primitive data types with initialization   
Example:
//Decimal  int data type   
int i1 = 200;  
//Binary  assigned to int data type  
int i2 = 0B00011;  
//Octal  assigned to int data type  
int i3 = 011;  
//Hexadecimal assigned to an int data type   
int i4 = 0x071ff;  
//Floating-point   data type end with F and f       
float f = 23435.45637F;   
//double data type end with D and d     
double d = 43536376.3455365D    
//double data type without D and d     
double d1 = 4253636.4536;  
//Character data type    
char c = 'a';    
//Boolean data type  
boolean b = true;    
     
 