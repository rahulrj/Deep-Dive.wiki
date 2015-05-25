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