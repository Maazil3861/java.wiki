HOW DATA IS ACCEPTED FROM KEYBOARD ?    
We need three objects,     

1.System.in     
2.InputStreamReader   
3.BufferedReader    
InputStreamReader and BufferedReader are classes in java.io package.    
The data is received in the form of bytes from the keyboard by System.in which is an InputStream object.    
Then the InputStreamReader reads bytes and decodes them into characters.   
Then finally BufferedReader object reads text from a character-input stream, buffering characters so as to provide for the  
  efficient reading of characters, arrays, and lines.       
All numeric datas such as integer, float and double are read by readLine and read in the form of string data.     
so use this method for different data type such as int,float etc.  

Integer	int value = Integer.parseInt(br.readline() );   
Long	long value = Long.parseLong(br.readline() );    
Float	float value = Float.parseFloat(br.readline() );    
Double	double value = Double.parseDouble(br.readline() );    
Boolean	boolean value = Boolean.parseBoolean(br.readline() );    
Byte	byte value = Byte.parseByte(br.readline() );    
Short	short value = Short.parseShort(br.readline() );   
