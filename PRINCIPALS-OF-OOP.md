(1)    INHERITANCE
       Classes can share, obtain or "inherit" properities and methods that belogn to existing classes
A class that inherits from antoher is called a derived calss or a child class.
A base class can additional properities and mentods not present in the paren class that distinguishes it and provides  additional functionality.e.g. In real world example windows operating system.windows 98 had certain propertise and methods that were used in window xp. Window xp was derived from window 98. But it was still different from it.
       We can inherit a class using the extened keyword; 
Public class Flowers {
string name;
string color;
void pollination (){
}
}
public class Rose exends Flower{
}
                    

(2)   POLYMORPHISM
      Polymorphism erfers to the ability of a method to be used in different ways that is it can take different forms at different times. we will explain the concept with a simple example.
      Multiply two numbers togeter
Public int mul Num (int x, int y){
//
}


(3)   DATA ABSTRACTION
      Declare a class as absract in Java to use tte data abstration functionality. Once a class has been declared as abstract, however it can be instantiated. we can creat an abstract class using the abstract keyword. Abstract class may or may not contain abstract methods.
example declare abstract class .
Public abstract class example Abs{
//  declare your fields
//  declare normal methods
}


(4)    ENCAPSULATION
       Encapsulation refers to keeping objects with their methods in one place. A normal class in Java follows the encapsulation principle by default. 
       Lets creat a basic class that deals with an employee and his tasks at the office. 
Public class employee details{
private string employee name;
private string employee dept;
private int salary;
private int hours perday;
public void work(){
}
}