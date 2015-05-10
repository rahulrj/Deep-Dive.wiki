A synchronized block in Java is synchronized on some object.All synchronized blocks synchronized on the same object can only have one thread executing inside them at the same time.
All other threads attempting to enter the synchronized block are blocked until the thread inside the synchronized block exits the block.

The synchronized keyword can be used to mark four different types of blocks:
* Instance methods
* Static methods
* Code blocks inside instance methods
* Code blocks inside static methods

## Synchronized instance
```
public synchronized void setBalance(int value){
      this.balance=value
  }
```
A synchronized instance method in Java is synchronized on the instance (object) owning the method. 
Thus, each instance has its synchronized methods synchronized on a different object: the owning instance.
Now suppose a thread tries to set the balance value and another thread tries to read the balance value using getBalance(), then both methods should be declared with synchronized keyword for the second thread to see the updated value.

## Synchronized Static Methods
Static methods are marked as synchronized just like instance methods using the synchronized keyword. Here is a Java synchronized static method example:
```
public static synchronized void add(int value){
      count += value;
  }
  
```
Synchronized static methods are synchronized on the class object of the class the synchronized static method belongs to. Since only one class object exists in the Java VM per class, only one thread can execute inside a static synchronized method in the same class.

## Synchronized Blocks in Instance Methods
```
public void add(int value){

    synchronized(this){
       this.count += value;   
    }
  }
```
The object taken in the parentheses by the synchronized construct is called a monitor object. The code is said to be synchronized on the monitor object.  A synchronized instance method uses the object it belongs to as monitor object. Only one thread can execute inside a Java code block synchronized on the same monitor object.

##Synchronized Blocks in Static Methods
```
   public class MyClass {

    public static synchronized void log1(String msg1, String msg2){
       log.writeln(msg1);
       log.writeln(msg2);
    }

  
    public static void log2(String msg1, String msg2){
       synchronized(MyClass.class){
          log.writeln(msg1);
          log.writeln(msg2);  
       }
    }
  }
```
Only one thread can execute inside any of these two methods at the same time.Had the second synchronized block been synchronized on a different object than MyClass.class, then one thread could execute inside each method at the same time

Java synchronized keyword is also re-entrant in nature it means if a java synchronized method calls another synchronized method which requires same lock then current thread which is holding lock can enter into that method without acquiring lock
