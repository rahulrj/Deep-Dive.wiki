## Parcel
A short definition of an Android Parcel would be that of a message container for lightweight, high-performance Inter-process communication (IPC). On Android,  a "process" is a standard Linux one, and one process cannot normally access the memory of another process, so with Parcels, the Android system decomposes objects into primitives that can be marshaled/unmarshaled across process boundaries

But Parcels can also be used within the same process, to pass data across different components of a same application. As an example, a typical Android application has several screens, called "Activities" , and needs to communicate data or action from one Activity to the next. To write an object than can be passed through, we can implement the Parcelable interface

##Parcelable
Its an interface for classes whose instances can be written to and restored from a Parcel.  Classes implementing the Parcelable interface must also have a static field called ```CREATOR```, which is an object implementing the  ```Parcelable.Creator``` interface.