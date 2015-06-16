### Strong Reference
A strong reference is an ordinary Java reference, the kind we use every day. As an example,
```
Object object=new Object()
```
creates a new instance of ```Object``` and stores a strong reference to it in the variable ```object```.If an object is reachable via a chain of strong references (strongly reachable), it is not eligible for garbage collection. As we don't want the garbage collector destroying objects we're working on,this is one of the normal cases.