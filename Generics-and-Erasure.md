## Generics and Inheritance
The following will compile fine with Generics
```
Box<Number> box = new Box<Number>();
box.add(new Integer(10));   // OK
box.add(new Double(10.1));  // OK
```

But the following method wont compile
```public void boxTest(Box<Number> n) { /* ... */ }```
This is because because``` Box<Integer>``` and ```Box<Double>``` are not subtypes of ```Box<Number>```.If there are two concrete types A and B (for example, Number and Integer), ```MyClass<A>``` has no relationship to ```MyClass<B>```, regardless of whether or not A and B are related. The common parent of ```MyClass<A>``` and ```MyClass<B>``` is Object.

## Type Inference
It enables you to invoke a generic method as you would an ordinary method, without specifying a type between angle brackets.
Also,You can replace the type arguments required to invoke the constructor of a generic class with an empty set of type parameters (<>) as long as the compiler can infer the type arguments from the context like the following.
```Map<String, List<String>> myMap = new HashMap<>();``` 
But ```Map<String, List<String>> myMap = new HashMap();``` will generate an unchecked conversion warning because the HashMap() constructor refers to the HashMap raw type, not the ```Map<String, List<String>>``` type:

### Target Types
The target type of an expression is the data type that the Java compiler expects depending on where the expression appears. For the function ```static <T> List<T> emptyList();```, if we call it as
```
List<String> listOne = Collections.emptyList();
```
This statement is expecting an instance of ```List<String>``` this data type is the target type. Because the method ```emptyList()``` returns a value of type ```List<T>```, the compiler infers that the type argument T must be the value ```String```. 

Consider the following method:
```
void processStringList(List<String> stringList) {
    // process stringList
}
```
Suppose you want to invoke the method ```processStringList``` with an empty list. In Java SE 7, the following statement does not compile:
```
processStringList(Collections.emptyList())
```

The invocation of ```Collections.emptyList``` returns a value of type ```List<Object>```, which is incompatible with the method ```processStringList```. Thus, in Java SE 7, you must specify the value of the value of the type argument as follows ```processStringList(Collections.<String>emptyList())```

This is no longer necessary in Java SE 8. The notion of what is a target type has been expanded to include method arguments, such as the argument to the method ```processStringList```. In this case, ```processStringList``` requires an argument of type ```List<String>```. The method ```Collections.emptyList``` returns a value of ```List<T>```, so using the target type of ```List<String>```, the compiler infers that the type argument T has a value of String. Thus, in Java SE 8,it compiles fine.

## Wildcards

### Upper Bounded Wildcards
Its used  to relax the restrictions on a variable. To write the method that works on lists of Number and the subtypes of Number, such as Integer, Double, and Float, we would write
```
public static void process(List<? extends Number> list) { /* ... */ }
```
### Unbounded Wildcards
The unbounded wildcard type is specified using the wildcard character (?), for example, ```List<?>```. This is called a list of unknown type. For example, a function which accepts ```List<Integer>```, ```List<String>```, ```List<Double>``` is ```printList(List<?> list)```. It's important to note that ```List<Object>``` and ```List<?>``` are not the same. You can insert an Object, or any subtype of Object, into a ```List<Object>```. But you can only insert null into a ```List<?>.

### Lower Bounded Wildcards
A lower bounded wildcard restricts the unknown type to be a specific type or a super type of that type.A lower bounded wildcard is expressed using the wildcard character ('?'), following by the super keyword, followed by its lower bound: ```<? super A>```.

### Wildcards And Subtyping
As we know, the following throws compile error
```
List<B> lb = new ArrayList<>();
List<A> la = lb; 
```
because ```List<Integer>``` is not a subtype of ```List<Number>```. But the following will work fine
```
List<? extends Integer> intList = new ArrayList<>();
List<? extends Number>  numList = intList;
```

## Erasure
Java compiler applies type erasure to replace all type parameters in generic types with their bounds or Object if the type parameters are unbounded. The produced bytecode, therefore, contains only ordinary classes, interfaces, and methods.

### Erasure of Generic Types
During the type erasure process, the Java compiler erases all type parameters and replaces each with its first bound if the type parameter is bounded, or Object if the type parameter is unbounded. For example for
```
public class Node<T> {
    private T data;
    private Node<T> next;
}
```
```T``` is replaced by ```Object``` everywhere. 
In case of a bounded type parameter
```
public class Node<T extends Comparable<T>> {
  ...
}
``` 
```T``` is replaced by ```Comparable``` at runtime.
Same is the case with generic parameters in methods.

## Generics Restrictions
* Generic Types cannot be instantiated with Primitive Types.  
* Instances of Type Parameters cannot be  created.
* As a workaround, you can create an object of a type parameter through reflection:
 ```
 public static <E> void append(List<E> list, Class<E> cls) throws Exception {
     E elem = cls.newInstance();   
     list.add(elem);
 }
 ```
* Cannot Declare Static Fields Whose Types are Type Parameters
* Cannot Create Arrays of Parameterized Types
* Cannot Create, Catch, or Throw Objects of Parameterized Types
* Cannot Overload a Method Where the Formal Parameter Types of Each Overload Erase to the Same Raw Type