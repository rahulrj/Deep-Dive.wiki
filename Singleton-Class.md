Class whose only one instance can exist at a time. A common syntax of making a class Singleton is
```
private static Singleton _instance;
public static Singleton getInstance() {
        if (_instance == null) {
            _instance = new Singleton();
        }
        return _instance;
}
```
But this code is not synchronized. If multiple threads try to create an instance of the class at the same time, it will create multiple instances of the class. So to prevent this, we can make the whole function as ```Synchronized```. Since it is already a static function, making it synchronized will allow only one thread at a time inside it. But we should try to synchronize a minimum block of code which is possible as synchronization on a whole function is quite a costly affair. Also,You need to bear cost of synchronization all 
the time you call this method, while synchronization is only needed on first class, when Singleton instance is created.So the following method is one of the ways to keep only a part of the code synchronized.

## Double Checked Locking

```
public static Singleton getInstanceDC() {
  if (_instance == null) {
    synchronized (Singleton.class) { 
       if (_instance == null) { 
          _instance = new Singleton();
        } 
     }
   } 
return _instance; 
}
```
Here first check ensures that we dont always make a call to the synchronized block every time we try to get an instance of the class. And the second check is obviously needed.As there are two checks involved, it is called Double Checked Locking.

But this code will also break sometimes in case of multiple threads. Lets say there are two thread A and B and thread A goes first in the synchronized block. By the time thread B passes ```_instance == null```, thread A might not construct new Singleton().It is not guaranteed  that assignment to ```_instance``` happens-before creation of the object. The object might me in the creation phase still. So when Thread B comes in the synchronized block, it will see the ```_instance``` as ```NULL``` and again create an instance.
The solution for this is to make the ```_instance``` as ```volatile```.  In case one thread reads and writes the value of a volatile variable, and other threads only read the variable, then the reading threads are guaranteed to see the latest value written to the volatile variable. Without making the variable volatile, this would not be guaranteed.

## Another Thread Safe Singleton
```
public class Singleton{
    private static final Singleton INSTANCE = new Singleton();
  
    //to prevent creating another instance of Singleton
    private Singleton(){}

    public static Singleton getSingleton(){
        return INSTANCE;
    }
}
```
This is more efficient than the above two methods. The ```INSTANCE``` gets created when this class is loaded into memory. So there is no need to make it thread safe also. 

## Enum Singleton

Enum is thread safe and implementation of Singleton through Enum ensures that your singleton will have only one instance even in a multithreaded environment. 
```
public enum SingletonEnum {
  INSTANCE;
  public void doStuff(){
    System.out.println("Singleton using Enum");
  }
}
```
Enum is a special case of Class declaration.It actually compiles to the following
```
public final class SingletonEnum {
    public final static SingletonEnum  INSTANCE = new SingletonEnum (); 
}
```
When your code first accesses INSTANCE, the class MySingleton will be loaded and initialized by the JVM. This process initializes the static field above once