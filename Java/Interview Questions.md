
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