## Parcel
A short definition of an Android Parcel would be that of a message container for lightweight, high-performance Inter-process communication (IPC). On Android,  a "process" is a standard Linux one, and one process cannot normally access the memory of another process, so with Parcels, the Android system decomposes objects into primitives that can be marshaled/unmarshaled across process boundaries

But Parcels can also be used within the same process, to pass data across different components of a same application. As an example, a typical Android application has several screens, called "Activities" , and needs to communicate data or action from one Activity to the next. To write an object than can be passed through, we can implement the Parcelable interface

##Parcelable
Its an interface for classes whose instances can be written to and restored from a Parcel.  Classes implementing the Parcelable interface must also have a static field called ```CREATOR```, which is an object implementing the  ```Parcelable.Creator``` interface. This is the only function in ```Parcelable``` class which i understood properly.
The ```Creator``` interface has two methods
```
public T createFromParcel(Parcel source);
```
This creates a new instance of the ```Parcelable``` class, instantiating it from the given Parcel whose data had previously been written by ```writeToParcel()```.
and the other function is mentioned below, which creates an array of ```Parcelable``` class.
```
public T[] newArray(int size);
```

There is one other interface  ```ClassLoaderCreator``` and other things like ```PARCELABLE_WRITE_RETURN_VALUE``` and ```describeContents()``` which i really didnt understand at this point as there are many things related to it like ```ClassLoader``` etc . So cant write anything about them.


The method of writing ```Parcelable``` is straight forward and is given well on developer site.In a special case when an object references another object, obviously we have to make the other object as ```Parcelable``` as well.
```
public class ObjectB implements Parcelable {   
    private ObjectA obj; 
}
```
In ```writeToParcel()``` method of ObjectB, pass ObjectA with flags as
```
@Override public void writeToParcel(Parcel dest, int flags) {
   dest.writeParcelable(obj, flags);
}
```
and while creating the instance of the parcel
```
private void readFromParcel(Parcel in) {
   obj = in.readParcelable(ObjectA.class.getClassLoader()); 
}
```


