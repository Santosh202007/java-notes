
# **11. Important Object Class Interview Questions**

Let's cover some deeper questions that interviewers commonly ask.

### **Q1. Is Object the parent of every Java class?**

Yes. Every Java class directly or indirectly inherits from `Object`.

However, interfaces do not extend `Object`. Classes implementing interfaces still inherit from `Object` through their class hierarchy.

### **Q2. Can we override all Object class methods?**

No.

For example:

- `toString()` – Yes.
    
- `equals()` – Yes.
    
- `hashCode()` – Yes.
    
- `getClass()` – No, it is final.
    
- `wait()` – No, these methods are final.
    
- `notify()` – No, final.
    
- `notifyAll()` – No, final.
    
- `clone()` – Technically overridable, subject to its access and exception rules.
    
- `finalize()` – Historically overridable, but deprecated.
    

### **Q3. What happens if we override** `equals()` **but not** `hashCode()`**?**

Objects that are logically equal might have different hash codes.

This violates the hash code contract and can cause unexpected behavior in `HashMap` and `HashSet`.

### **Q4. Can we create an Object class object?**

Yes.

```
Object obj = new Object();
```

This is perfectly valid.

### **Q5. Can an Object reference hold any object?**

It can hold a reference to an instance of any reference type, including arrays.

```
Object a = new Student();
Object b = new String("Hello");
Object c = new int[]{1, 2, 3};
```

But it cannot directly hold primitive values without conversion:

```
Object x = 10;
```

This works because Java automatically boxes `10` into an `Integer`.

### **Q6. Can we call child-specific methods using an Object reference?**

Consider:

```
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking");
    }
}
```

Now:

```
Object obj = new Dog();
```

Can you do:

```
obj.bark(); // Compilation error
```

No.

Why?

Because the compiler checks the reference type.

The `Object` class doesn't declare `bark()`.

You would need to downcast:

```
Dog d = (Dog) obj;
d.bark();
```

This is an important connection between inheritance, reference types and polymorphism.

# **12. Complete Object Class Summary**

| Method            | Return type | Important detail                         |
| ----------------- | ----------- | ---------------------------------------- |
| `toString()`      | `String`    | String representation                    |
| `equals(Object)`  | `boolean`   | Logical equality when overridden         |
| `hashCode()`      | `int`       | Hash code                                |
| `getClass()`      | `Class<?>`  | Runtime class                            |
| `clone()`         | `Object`    | Shallow copy by default                  |
| `wait()`          | `void`      | Wait indefinitely                        |
| `wait(long)`      | `void`      | Wait with timeout                        |
| `wait(long, int)` | `void`      | Wait with millisecond/nanosecond timeout |
| `notify()`        | `void`      | Wake one waiting thread                  |
| `notifyAll()`     | `void`      | Wake all waiting threads                 |
| `finalize()`      | `void`      | Deprecated legacy method                 |

# **13. What You Must Master for Interviews**

I would prioritize them like this:

**Priority 1 — Must master**

Essential

- `equals()` and `==`
    
- `hashCode()` contract
    
- `toString()`
    
- `getClass()`
    
- Object as the root class
    
    **Priority 2 — Important**
    
    Advanced OOP
    
- `clone()`
    
- Shallow copy vs deep copy
    
- `Cloneable`
    
- Object reference and upcasting
    
    **Priority 3 — Multithreading**
    
    Learn later
    
- `wait()`
    
- `notify()`
    
- `notifyAll()`
    
- `finalize()` and why it is deprecated




1. What is an enum, and why do we use it?
    
2. Are enum constants objects?
    
3. Can an enum have a constructor?
    
4. Can enum constructors be public?
    
5. Can an enum extend a class?
    
6. Can an enum implement multiple interfaces?
    
7. Can enums have abstract methods?
    
8. What is the difference between `values()` and `valueOf()`?
    
9. What does `ordinal()` return, and why should you avoid relying on it?
    
10. Can you compare enum constants using `==`?
    
11. Can an enum have instance variables and methods?
    
12. What happens if you add a new enum constant to an existing application?








13. What are annotations in Java?
    
14. Do annotations execute code?
    
15. What is the difference between `@interface` and `interface`?
    
16. What are meta-annotations?
    
17. Explain all three retention policies.
    
18. What happens if you don't specify `@Retention`?
    
19. What is the purpose of `@Target`?
    
20. What is the difference between `@Inherited` and normal inheritance?
    
21. How do you create a custom annotation?
    
22. How do you access annotations using reflection?
    
23. What is annotation processing?
    
24. How does Spring Boot use annotations?



## **10. Important interview points**

1. Try-with-resources was introduced in Java 7.
    
2. It automatically closes resources.
    
3. Resources must implement `AutoCloseable` or `Closeable`.
    
4. The `close()` method is called even when the try block throws an exception.
    
5. Multiple resources can be declared, separated by semicolons.
    
6. Resources close in reverse order of initialization.
    
7. Suppressed exceptions can be retrieved using `getSuppressed()`.
    
8. Resource closing happens before the associated `catch` and `finally` blocks execute.












## **15. Best practices**

When writing production Java applications:

1. Catch specific exceptions instead of catching generic `Exception` everywhere.
    
2. Never leave catch blocks empty.
    
3. Don't use exceptions for ordinary control flow.
    
4. Preserve the original exception when wrapping it in another exception.
    
5. Use try-with-resources for files, database connections, and other closeable resources.
    
6. Don't unnecessarily catch `Error`.
    
7. Provide meaningful exception messages.
    
8. Create custom exceptions when they communicate meaningful application-specific failures.
    
9. Avoid returning from `finally`.
    
10. Log exceptions with sufficient context without exposing sensitive information.
    

## **16. Complete exception-handling summary**

**Your interview revision sheet**

|Concept|Remember|
|---|---|
|`Throwable`|Root of exceptions and errors|
|Checked exception|Must catch or declare|
|Unchecked exception|No compulsory handling|
|`Error`|Serious JVM/system-level problem|
|`try`|Contains potentially failing code|
|`catch`|Handles matching exceptions|
|`finally`|Cleanup code|
|`throw`|Explicitly throws an exception|
|`throws`|Declares possible propagation|
|Propagation|Exception travels up call stack|
|Custom exception|Application-specific exception|
|Try-with-resources|Automatically closes resources|
|Suppressed exception|Additional exception during cleanup|

## **17. Interview questions**

These are the questions I'd expect you to prepare thoroughly:

**Fundamentals**

1. What is an exception?
    
2. Explain the Java exception hierarchy.
    
3. Difference between checked and unchecked exceptions?
    
4. Difference between Exception and Error?
    
5. Difference between compile-time errors and runtime exceptions?
    

**Try-catch**  
6. Can we have multiple catch blocks?  
7. What happens when the first statement in a try block throws an exception?  
8. Can we write try without catch?  
9. Can we write catch without try?  
10. What is multi-catch?  
11. Why should child exceptions come before parent exceptions?

**Finally**  
12. What is the purpose of finally?  
13. Does finally always execute?  
14. What happens if try contains a return statement?  
15. What happens if finally also contains return?  
16. Can finally throw an exception?

**Advanced**  
17. Difference between throw and throws?  
18. Explain exception propagation.  
19. How do you create custom exceptions?  
20. What is try-with-resources?  
21. What is AutoCloseable?  
22. What are suppressed exceptions?  
23. Explain exception handling in method overriding.  
24. Can main() declare throws IOException?  
25. What happens when an exception occurs inside a catch block?