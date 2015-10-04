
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
  *  public string next line():
             it moves the scanner position to next line 
     and return the value as string .
  * public byte next Byte():
           it scans the next token as a byte.
 * public shot next short():
          it scans the next token as a short value.
 * public int next int();
           it scans the next token as an int value.
 * public float next float();
           it scan the next token as a float value.
* public double next double():
           it scan the next token as a double value.
        
 Java scanner example:
      simple example of the Java scanner which reads the int,string,and double value 
 as an input:
  
   Import Java.Util.Scanner;
   class scanner Test{
   Public static void main(string args[]){
scanner in=new scanner(system.in);
System.out.Println("enter roll no");
int roll no=in.next int();
System.out.Println("ENTER YOUR NAME");
STRING NAME =IN.NEXT();
SYSTEM.out.Println("enter your fee");
double fee=in.next double();
System.out.Println("roll no:"+roll no+"name:"+name+"fee:"+fee);
}

}
  





              



