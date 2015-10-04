
what is Java. util ?
 Ans:
      Java util package contains classes that deals with collections,events,date and time internationalization and                various helpful utilities.
some classes of Java.Util given below:
classes of Java:
* Java array set.
* Java bit set. 
* Java calendar.
* Java  dictionary.
* Java formatter.
* Java hash map.
* Java linked list.
* Java locale.
* Java properties.
* Java scanner.
* Java service loader.
* Java stack.
* Java vector.
scanner class:
                There are various ways to get input from the keyboard.one of them is Java.Util.Scanner.

               Java util class breaks the input into token using delimiter whitespace by default.it provide many 

               methods to read and purse different preemptive values.


**Most common methods of scanner class:**
  *  public string next():
            it return the next token from the scanner. 
  *  public string nextline():
             it moves the scanner position to next line 
     and return the value as string .
  * public byte nextByte():
           it scans the next token as a byte.
 * public shot nextshort():
          it scans the next token as a short value.
 * public int next int();
           it scans the next token as an int value.
 * public float nextfloat();
           it scan the next token as a float value.
* public double nextdouble():
           it scan the next token as a double value.
        
 Java scanner example:
      simple example of the Java scanner which reads the int,string,and double value 
 as an input:
  
   Import Java.Util.Scanner;
   class scanner Test{
   Public static void main(string args[]){
scanner in=new scanner(system.in);
System.out.Println("enter roll no");
int roll no=in.nextint();
System.out.Println("ENTER YOUR NAME");
STRING NAME =IN.NEXT();
SYSTEM.out.println("enter your fee");
double fee=in.nextdouble();
System.out.println("roll no:"+roll no+"name:"+name+"fee:"+fee);
}

}
  
**more packages in Java ** 

   Java system package are collections of classes,interfaces and enumerated types.different Java system packages are as follows:
* Java.math package:
        this Java.math package is a Java system package that performs multi precisions arithmetic in your program
        
* Java.Lang package:
     the Java.Lang package is a Java system package that contains core classes related to language functionality and runtime system.
* Java.Io package:
    the Java.Io package is Java system package that offers the input and output operations.
* Java.Nio package:
        it is Java system package that contains classes and interfaces related to new input/output framework.
*  Java.net package:
      
              the Java.net package is a Java system package that is imported to performs network operations.
*   Java.security package:
     this Java.security package is a Java system package that is used to create user interfaces and performs graphic programing on it.
* Java.Applet package:
          
 the Java.Applet package is a Java system package that is used to creates applets. 