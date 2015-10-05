 ****what is Abstract in java?****
An abstract class is a class that can't be instantiated.Its only purpose is for other classes to extend methods in the abstract class(have to be declare class abstract)which means the standing concrete class must override them as they have no body.Whwn an abstract class is subclassed,the subclass usually provides implementations for all of the abstract methods in its parent class.
An abstract method is a method that is declared but contains no implementations.
**What is interface in java?**
An interface in java is similar to a class,but the body of an interface can include only abstract methods and final fields(constants).A class implements an interface by providing code for each method declared by the interface.
An interface in java is a bluprint of a class.It has static contents and abstract methods only.
 
**Why use java interface?**
There are mainly three reasons to use interface.They are given below:
* It is used to achieve fully abstraction.
* By interface, we can support the functionality of multiple inheritance.
* It is used to achieve loose couplings.
**example of interface :**
interface printable{
void print();
}
class table implements printable{
public void print(){
System.out.println("Hello");}
public static void main(strings args[]){
table obj=new table();
obj.print();
}
}