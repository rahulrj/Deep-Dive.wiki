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