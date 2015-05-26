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