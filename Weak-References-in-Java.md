### Strong Reference
A strong reference is an ordinary Java reference, the kind we use every day. As an example,
```
Object object=new Object()
```
creates a new instance of ```Object``` and stores a strong reference to it in the variable ```object```.If an object is reachable via a chain of strong references (strongly reachable), it is not eligible for garbage collection. As we don't want the garbage collector destroying objects we're working on,this is one of the normal cases. 

### Weak Reference
A weak reference, simply put, is a reference that isn't strong enough to force an object to remain in memory. Weak references allow you to leverage the garbage collector's ability to determine reachability for you, so you don't have to do it yourself. It can be created like this
```
WeakReference<Object> weakObject = new WeakReference<Object>(object);
```
and then elsewhere in the code we can use weakObject.get() to get the actual Widget object. The weak reference isn't strong enough to prevent garbage collection, so we may find (if there are no strong references to the widget) that weakObject.get() suddenly starts returning null.
 
One common example that will help in getting to ```Weakreferenece``` is that suppose we store key-value pair in a HashMap and the key in this is a variable that holds a strong reference to an object.Now at any point of time in the program, if the key object becomes NULL, then ideally the key-value pair should be removed from the HashMap. But it wont be removed in this case.  
But if the key is a weak reference to an object, then it will be removed anytime by the GC. So if the key is GCed, then the corresponding value will be removed from the map too.  

Another common example is suppose that we store some images in our cache memory and if the cache contains a strong reference to those images, then those images wont be ever removed by the GC. We will have to manually determine which images are no longer needed and then remove them. But if the cache has a weak reference, it will be automatically removed by the garbage collector.

### Reference Queue
Since weak references are also objects, we need to clean them up if the object that they have been referencing to has become garbage. So we need to pass a ```ReferenceQueue``` into the constructor at the time of creation of the weak reference.Then the garbage collector will append that weak reference to the ```ReferenceQueue``` when it is no longer needed. And the queue can be processed and cleaned up at regular intervals.

### Soft Reference
Soft references behave the same like Weak reference, but they are retained as long as the memory is available in plenty.So they wont be disposed immediately at GC, if some memory is available for them to live.So they are the best options for an image cache. Because in this case, the GC will remove the image when the memory is not available.

### Phantom Reference
They are the rarely used reference type. Calling ```get()``` on a  Phantom Reference will always return NULL. When we construct a phantom reference we must always pass in a ```ReferenceQueue```.So a phantom reference can be used to see when the object is GCed. The phantom reference is enqueued after it has been physically removed from memory — as opposed to weak references which are enqueued before they’re finalized or GCed. 