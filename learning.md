DIFFERENT METHODS OF CLASSES ARE
METHODS
•	Int NextInt ()
•	Long next Long ()
•	Float next Float ()
•	Double next Double ()
•	String next ()
•	String next Line ()
•	Void close ()
SCANNER CLASS:
The scanner class is a class in java.util which allows the user to read values of various types.
Program of nextInt ()
Import java.util;
Public static void main (String [] args) {
String s=’’Hello World! 3+3.0=6.0 true’’;
Scanner scanner=new scanner(s);
While (Scanner.hasNext ()) {
If (scanner.hasNextInt ()) {
System.Out.println (‘’found:’’scanner.nextInt ());
System.Out.println (‘’Not Found:’’+scanner. Next ());
}
Scanner. Close ();
}
}


