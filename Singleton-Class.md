Class whose only one instance can exist at a time. A common syntax of Singleton is
```
private static Singleton _instance;
public static Singleton getInstance() {
        if (_instance == null) {
            _instance = new Singleton();
        }
        return _instance;
}
```