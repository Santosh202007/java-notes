# Java OOP

> "Object-Oriented Programming (OOP) is a programming paradigm that organizes software around **objects**, which combine data (attributes) and behavior (methods)."

## Why OOP?

Before OOP, programs were written as a collection of functions. As applications grew larger, this became difficult to manage.

OOP solves these problems by promoting:
- Modularity
- Reusability
- Scalability
- Maintainability
- Security through encapsulation

## Real-Life Example

Imagine a **Car**.

A car has:

Attributes

- Brand
- Color
- Speed
- Fuel Level

Behaviors

- Start()
- Stop()
- Accelerate()
- Brake()

In Java:

```
class Car {
    String brand;
    String color;
    int speed;

    void start() {}
    void stop() {}
}
```

The class is the blueprint.

An object is the actual car.

---

## OOP Workflow

```
Class
      ↓
Object
      ↓
Fields (State)
Methods (Behavior)
```

## Advantages of OOP

- Easy to organize code
- Easier debugging
- Code reuse
- Better teamwork
- Easier testing
- Easier maintenance
- Closer to real-world modeling

---

## Disadvantages

- Slightly higher memory usage
- Can be overkill for very small programs
- Requires good design

## Where is OOP Used?

- Spring Boot Applications
- Android Apps
- Desktop Applications
- Game Development
- Banking Systems
- E-commerce Platforms
- Enterprise Software

## Key Points
- OOP organizes programs using **objects**.
- Objects combine **data**(Attributes) and **behavior**(Methods).
- A **class** is a blueprint; an **object** is an instance of that blueprint.
- The four pillars of OOP are **Encapsulation, Inheritance, Polymorphism, and Abstraction**.
- Java is an object-oriented language built around these principles.


## Basic Code
```
class Calculator
{
public int add(int n1,int n2)
{
int r=n1+n2;
return r;
}
}

public class Demo
{
public static void main(String args[])
{
int num1=4;
int num2=5;
Calculator calc=new Calculator();
int result=calc.add(num1,num2);
System.out.println(result);
}
}

```

->example explanation
#### Step 1: Creating a Class

```
class Calculator
```

A **class** is a blueprint for creating objects.

Think of it like the design of a calculator. It defines what a calculator can do, but it is **not** an actual calculator.

---

#### Step 2: Defining a Method

```
public int add(int n1, int n2)
```

This defines a method named `add`.

Breaking it down:

|Part|Meaning|
|---|---|
|`public`|Accessible from anywhere|
|`int`|Method returns an integer|
|`add`|Method name|
|`(int n1, int n2)`|Two integer parameters|

---

#### Step 3: Method Body

```
int r = n1 + n2;
return r;
```

The method:

1. Adds `n1` and `n2`.
2. Stores the result in `r`.
3. Returns `r`.

If `n1 = 4` and `n2 = 5`:

```
r = 4 + 5
r = 9
```

Then:

```
return r;
```

returns `9`.

---

#### Step 4: The Main Method

```
public static void main(String args[])
```

This is the **entry point** of every Java application.

Execution starts here.

---

#### Step 5: Declaring Variables

```
int num1 = 4;
int num2 = 5;
```

Two integer variables are created and initialized.

Memory:

```
num1 → 4
num2 → 5
```

---

#### Step 6: Creating an Object

```
Calculator calc = new Calculator();
```

This is one of the most important lines in OOP.

It has three parts:

```
Calculator
```

The **class name** (type of the object).

```
calc
```

The **reference variable**.

```
new Calculator()
```

Creates a new `Calculator` object in memory.

Memory representation:

```
Stack                    Heap
-----                    ----------------
calc ------------------> Calculator Object
```

The variable `calc` does **not** store the object itself. It stores a **reference (address)** to the object.

---

#### Step 7: Calling a Method

```
int result = calc.add(num1, num2);
```

Here's what happens:

1. `calc` refers to the `Calculator` object.
2. Java finds the `add()` method in that object.
3. Passes:
    - `num1 = 4`
    - `num2 = 5`
4. The method returns `9`.
5. `result` stores `9`.

Memory:

```
result → 9
```

---

#### Step 8: Printing the Result

```
System.out.println(result);
```

Output:

```
9
```

example 2:-
```

class Student {

    // Attributes (Instance Variables)
    String name;
    int age;

    // Method (Behavior)
    void display() {
        System.out.println("Name : " + name);
        System.out.println("Age  : " + age);
    }
}

public class Demo {
    public static void main(String[] args) {

        // Creating Object 1
        Student s1 = new Student();
        s1.name = "Santosh";
        s1.age = 19;

        // Creating Object 2
        Student s2 = new Student();
        s2.name = "Rahul";
        s2.age = 20;

        // Calling Methods
        s1.display();
        System.out.println();

        s2.display();
    }
}
```
#### Output
`Name : Santosh`
`Age  : 19`

`Name : Rahul`
`Age  : 20`

#### What happens at the back
```
Class (Loaded Once)

Student
│
├── name
├── age
└── display()

--------------------------------------------

Stack                          Heap
-----                          -------------------------

s1 ------------------------->  Student Object #1
                               name = "Santosh"
                               age = 19

s2 ------------------------->  Student Object #2
                               name = "Rahul"
                               age = 20
```

#### Key Points

- A **class** is a blueprint.
- `Student` is the class.
- `s1` and `s2` are **reference variables** stored in the stack.
- `new Student()` creates an object in the heap.
- Every object has its **own copy** of instance variables (`name`, `age`).
- Multiple objects can be created from the same class.
- Methods (`display()`) define the behavior of the object.
# Method Overloading

**Method overloading** means **having multiple methods with the same name in the same class, but with different parameter lists.**

The compiler decides which method to call based on the arguments you pass. This is called **compile-time polymorphism** or **static polymorphism**.

The parameter list can differ by:

- Number of parameters
- Type of parameters
- Order of parameters
## Code
```  
class Calc
{
    void add(int n1, int n2)
    {
        System.out.println(n1 + n2);
    }

    void add(int n1, int n2, int n3)
    {
        System.out.println(n1 + n2 + n3);
    }

    double add(double n1, int n2)
    {
        return n1 + n2;
    }
}

public class d
{
    public static void main(String args[])
    {
        Calc c = new Calc();

        c.add(1, 2);

        c.add(1, 3, 4);

        double pus = c.add(9.01, 2);

        System.out.println(pus);
    }
}
```

**Both `private` and `final` methods can be overloaded.** ✅

Remember the key distinction:

> **Overloading = same method name, different parameters.**  
> **Overriding = same method signature in child class.**

### 1. `private` methods can be overloaded ✅

```
class Animal {
    private void sound() {
        System.out.println("sound");
    }

    private void sound(int x) {
        System.out.println("sound with int");
    }
}
```

This is valid because the parameter lists are different.

```
sound()
sound(int)
```

### 2. `final` methods can be overloaded ✅

```
class Animal {
    final void sound() {
        System.out.println("sound");
    }

    final void sound(int x) {
        System.out.println("sound with int");
    }
}
```

Also valid.

`final` only prevents **overriding**, not overloading.





# Variable Types
## Instance Variables

An **instance variable** is declared **inside a class but outside any method, constructor, or block**.

- Belongs to an **object (instance)** of the class.
- Every object gets its own copy.
- Created when the object is created.
- Destroyed when the object is destroyed.
- Gets **default values** automatically.

### Example

```
class Student
{
    String name;    // Instance variable
    int age;        // Instance variable

    void display()
    {
        System.out.println(name + " " + age);
    }
}

public class Demo
{
    public static void main(String args[])
    {
        Student s1 = new Student();

        s1.name = "Santosh";
        s1.age = 19;

        s1.display();
    }
}
```
##  Local Variables

A **local variable** is declared **inside a method, constructor, or block**.

- Exists only inside that method/block.
- Created when the method starts.
- Destroyed when the method ends.
- **No default value**—you must initialize it before using it.

### Example

```
class Calculator
{
    void add()
    {
        int a = 10;      // Local variable
        int b = 20;      // Local variable

        int sum = a + b; // Local variable

        System.out.println(sum);
    }
}

public class Demo
{
    public static void main(String args[])
    {
        Calculator c = new Calculator();
        c.add();
    }
}
```

Here,

- `a`
- `b`
- `sum`

are all **local variables** because they exist only inside the `add()` method.

- `Instance variable = belongs to an object.`
- `Local variable = belongs to a method.`


A **method is not stored as a stack**. Instead:

- **The method's code** is stored once in the **Method Area** (part of the JVM memory).
- **When the method is called**, the JVM creates a **stack frame** for that method on the **Thread Stack**.
---


### Example

```
class Demo
{
    void add()
    {
        int a = 10;
        int b = 20;
        int sum = a + b;

        System.out.println(sum);
    }

    public static void main(String args[])
    {
        Demo d = new Demo();
        d.add();
    }
}
```

#### Before execution

```
Method Area
--------------------
main()
add()
```

The code for `main()` and `add()` is stored here.

---

#### When `main()` starts

```
Thread Stack
--------------------
|   main() Frame    |
--------------------
```

A **stack frame** is created for `main()`.

---

#### When `main()` calls `add()`

```
Thread Stack
--------------------
|    add() Frame    |  <-- Top of stack
|-------------------|
|   main() Frame    |
--------------------
```

The `add()` frame contains:

- Local variables (`a`, `b`, `sum`)
- Parameters (if any)
- Return address (where to go after finishing)

---

#### After `add()` finishes

The `add()` frame is popped off the stack.

```
Thread Stack
--------------------
|   main() Frame    |
--------------------
```

When `main()` finishes, its frame is also removed.

---

### Where everything is stored

| Memory Area     | Stores                                                                        |
| --------------- | ----------------------------------------------------------------------------- |
| **Method Area** | Class information, method bytecode, static variables                          |
| **Heap**        | Objects created using `new`                                                   |
| **Stack**       | One stack frame per method call (local variables, parameters, return address) |

### Important interview point

- ❌ **Methods are not created as stacks.**
- ✅ **Methods are stored in the Method Area.**
- ✅ **Each time a method is called, the JVM creates a stack frame for it on the thread's stack.**

This distinction is fundamental to understanding Java memory management.

## Static Variables
 Refer the Static section.

# Code For JVM INTERNALS

Let's use your code.

```
class Demo
{
    void add()
    {
        int a = 10;
        int b = 20;
        int sum = a + b;

        System.out.println(sum);
    }

    public static void main(String args[])
    {
        Demo d = new Demo();
        d.add();
    }
}
```

---

## JVM Memory

When this program runs, the JVM mainly uses these memory areas:

```
+--------------------------------------+
|          Method Area                 |
|--------------------------------------|
| Demo class                           |
| main() bytecode                      |
| add() bytecode                       |
+--------------------------------------+

+--------------------------------------+
|               Heap                   |
|--------------------------------------|
| Demo Object                          |
+--------------------------------------+

+--------------------------------------+
|         Thread Stack                 |
|--------------------------------------|
| Stack Frame of add()                 |
|--------------------------------------|
| Stack Frame of main()                |
+--------------------------------------+
```

Notice that **the stack is not inside the object or inside the class**. It is a **separate memory area** maintained by the JVM.

---

### Step 1 : Class is Loaded

When you run

```
java Demo
```

the JVM loads the class.

```
Method Area
-------------------------
Demo Class
main()
add()
```

No object exists yet.

No stack frame for `add()` exists.

---

### Step 2 : main() Starts

The JVM begins execution with

```
public static void main(...)
```

It creates a stack frame.

```
Thread Stack

------------------------
|       main()         |
------------------------
```

Inside this frame are

```
args
d (reference variable)
```

Currently

```
d = null
```

---

### Step 3 : Object Creation

Now

```
Demo d = new Demo();
```

creates an object.

```
Heap

------------------
Demo Object
------------------
```

The variable `d` is **not** inside the object.

It is inside the **main() stack frame**.

```
Stack

------------------------
main()
------------------------
d -----------+
             |
             |
Heap         |
------------------
Demo Object
------------------
```

---

### Step 4 : d.add()

Now

```
d.add();
```

The JVM creates **another stack frame**.

```
Thread Stack

------------------------
add()
a
b
sum
------------------------
main()
d
------------------------
```

Notice something important.

The stack now has **two frames**.

The top frame is always the currently executing method.

---

Inside the `add()` frame

```
a = 10
b = 20
sum = 30
```

So

```
Thread Stack

------------------------
add()

a = 10
b = 20
sum = 30
------------------------
main()

d --------+
------------------------
```

---

### Step 5 : add() Finishes

When execution reaches

```
}
```

the entire frame disappears.

```
Thread Stack

------------------------
main()

d --------+
------------------------
```

Variables

```
a
b
sum
```

are completely destroyed.

---

### Step 6 : main() Ends

After

```
}
```

the `main()` frame is also removed.

The stack becomes empty.

```
Thread Stack

(empty)
```

The object on the heap becomes unreachable because nothing references it anymore, so Java's **Garbage Collector** can reclaim that memory later.

---

### Final Memory Picture While `add()` Is Running

```
                    JVM MEMORY

+------------------------------------------+
|              Method Area                 |
|------------------------------------------|
| Demo Class                               |
| main()                                   |
| add()                                    |
+------------------------------------------+

+------------------------------------------+
|                 Heap                     |
|------------------------------------------|
| Demo Object                              |
+------------------------------------------+

+------------------------------------------+
|              Thread Stack                |
|------------------------------------------|
| add() Frame                              |
|   a = 10                                 |
|   b = 20                                 |
|   sum = 30                               |
|------------------------------------------|
| main() Frame                             |
|   d ------------------------------+      |
+-----------------------------------|------+
                                    |
                                    v
                             Demo Object
```

### The key idea

Many beginners imagine that **each method has its own permanent stack**. That's **not** how it works.

- The **code** for `add()` exists once in the **Method Area**.
- Every time `add()` is **called**, the JVM creates a **temporary stack frame** for that call on the **thread's stack**.
- When the method returns, that stack frame is removed.

So there is **one stack per thread**, and **each method call pushes a new frame onto that stack**. That's why it's called a **call stack**.



# Reference Variable
a reference variable can be **either local, instance, or static**.

## 1. Local Reference Variable

Declared inside a method.

```
class Student
{
}

public class Demo
{
    public static void main(String args[])
    {
        Student s = new Student();   // Local reference variable
    }
}
```

- `s` is a **reference variable**.
- It is **local** because it is declared inside `main()`.
- `s` lives on the **stack**.
- The `Student` object lives on the **heap**.

```
Stack                  Heap
------                 ----------------
s -------------------> Student Object
```

---

## 2. Instance Reference Variable

Declared inside a class but outside methods.

```
class Student
{
}

class College
{
    Student s = new Student();   // Instance reference variable
}
```

Here:

- `s` is still a **reference variable**.
- It is an **instance variable** because it belongs to every `College` object.

```
Heap
--------------------------------
College Object
    |
    | s
    v
Student Object
```

---

## Another Example

```
class Car
{
    Engine e;    // Instance reference variable

    void start()
    {
        Engine x = new Engine();   // Local reference variable
    }
}
```

- `e` → **Instance reference variable**
- `x` → **Local reference variable**

---

## 3.Static reference variable
```
class Student {
    String name;

    Student(String name) {
        this.name = name;
    }
}

class Test {
    static Student s = new Student("Santosh");

    public static void main(String[] args) {
        System.out.println(s.name); // ✅ Works 
        System.out.println(Test.s.name); // ✅ Also works
    }
}
```

## Simple Rule
A variable has **two properties**:

1. **What does it store?**
    - Primitive value (`int`, `double`, `char`, etc.)
    - Reference to an object (`Student`, `Car`, `String`, etc.)
2. **Where is it declared?**
    - Inside a method → **Local variable**
    - Inside a class, outside methods → **Instance variable**
    - With `static` → **Static variable**

So when you write:

```
Student s = new Student();
```

- `Student` → Reference type
- `s` → Reference variable
- If inside a method → **Local reference variable**
- If inside a class (outside methods) → **Instance reference variable**

This distinction is asked very often in Java interviews, so it's worth remembering.

## Note
local variable is part of the stack and instance variable is part of the heap

### Here's a simple example that declares both **instance variables** and **local variables**, then prints them from `main()`
```
class Student
{
    // Instance variables
    int age = 19;
    String name = "Santosh";

    public static void main(String args[])
    {
        // Local variables
        int x = 10;
        String city = "Hyderabad";

        // Creating an object
        Student s = new Student();

        // Printing instance variables
        System.out.println("Age: " + s.age);
        System.out.println("Name: " + s.name);

        // Printing local variables
        System.out.println("x: " + x);
        System.out.println("City: " + city);
    }
}
```

#### Output

```
Age: 19
Name: Santosh
x: 10
City: Hyderabad
```

---

#### Memory Layout

```
                 JVM MEMORY

Method Area
-------------------------
Student class
main()

Heap
-------------------------
Student Object
---------------
age = 19
name = "Santosh"

Thread Stack
-------------------------
main() Frame
-------------
x = 10
city = "Hyderabad"
s --------------------+
                      |
                      |
                      v
                Student Object(inside heap)
```

#### Observe carefully:

- `age` and `name` are **instance variables**, so they are stored **inside the object on the heap**.
- `x`, `city`, and `s` are **local variables**, so they are stored **in the `main()` stack frame**.
- `s` does **not** contain the object—it only stores a **reference** to the object in the heap.

This example is one of the best ways to visualize the difference between **instance variables (heap)** and **local variables (stack)**.

#  Encapsulation 
Bundling variables and methods that operate on that data into a single unit(class),while restricting direct access to the data

Hide the data and give controlled access to it
## Without Encapsulation ❌

```
 class Student {
    public String name;
    public int age;
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student();

        s.name = "Santosh";
        s.age = 100;    // Invalid age!
    }
}
```

### Problem
Anyone can modify the variables directly, even with invalid values.

## Real-life analogy

Think of an **ATM**.

- Your bank balance is **private**.
- You **cannot** directly change it.
- You interact through methods:
    - Withdraw
    - Deposit
    - Check Balance
The ATM controls what operations are allowed.

That's encapsulation.
 
### Access
so thing with the encapsulation is that you should use methods to access and modify data

```
class Human
{
    private String name;
    private int age;

    public void setname(String x)
    {
        name = x;
    }

    public void setage(int y)
    {
        age = y;
    }

    public String getname()
    {
        return name;
    }

    public int getage()
    {
        return age;
    }
}


public class demo
{
    public static void main(String args[])
    {
        Human h = new Human();

        h.setname("santosh");
        h.setage(19);
        
        System.out.println(h.getname());
        System.out.println(h.getage());
    }
}
```

the below code is the same as above
```
class Human {
    private String name;
    private int age;

    public void setName(String name) {
        this.name = name;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }
}

public class Demo {
    public static void main(String[] args) {
        Human h = new Human();

        h.setName("Santosh");
        h.setAge(19);

        System.out.println(h.getName());
        System.out.println(h.getAge());
    }
}
```

# Constructors

## this keyword

### Why use this keyword

Because it's much cleaner and easier to read.
this keyword refers to the current object.it is primarily used to distinguish between the instance variables and the method parameters when they have the  same name

### To initialize  default values when you are creating an object
#### method 1
```
class Human
{
    private String name = "Santosh";
    private int age = 19;

    public String getname()
    {
        return name;
    }

    public int getage()
    {
        return age;
    }
}

public class demo
{
    public static void main(String args[])
    {
        Human h = new Human();

        System.out.println(h.getname());
        System.out.println(h.getage());
    }
}
```

####  default constructor
A constructor is automatically called when you create a object.
A constructor has the same name as a class name
```
class Human
{
    private String name;
    private int age;

     Human()
    {
        name = "Santosh";
        age = 19;
    }

    public String getname()
    {
        return name;
    }

    public int getage()
    {
        return age;
    }
}

public class demo
{
    public static void main(String args[])
    {
        Human h = new Human();

        System.out.println(h.getname());
        System.out.println(h.getage());
    }
}
```

####  Parametrized constructor
```
class Human
{
    private String name;
    private int age;

    public Human(String o,int l) //Parametrized constructor
    {
        this.name =o;
        this.age = l;
    }

    public String getname()
    {
        return name;
    }

    public int getage()
    {
        return age;
    }
}

public class demo
{
    public static void main(String args[])
    {
        Human h = new Human("Santosh",19);

        System.out.println(h.getname());
        System.out.println(h.getage());
    }
}
```

### Note
A constructor is automatically called when you create a object even if you don't mention it.
## Constructor chaining
```
class Stud {
    String name;
    int age;

    // No-argument constructor
    Stud() {
        this("Santosh");
        System.out.println("No-argument constructor called");
    }

    // One-argument constructor
    Stud(String name) {
        this(name, 18);
        System.out.println("One-argument constructor called");
    }

    // Two-argument constructor
    Stud(String name, int age) {
        this.name = name;
        this.age = age;
        System.out.println("Two-argument constructor called");
    }

    void display() {
        System.out.println("Name : " + name);
        System.out.println("Age  : " + age);
    }
}

public class Constructor {
    public static void main(String[] args) {
        Stud s = new Stud();
        s.display();
    }
}
```
now all the initialization  happens at a single place
Constructor chaining is used to avoid code duplication and centralize object initialization. It does not create multiple objects; it only invokes another constructor on the same object using `this()`.

Super keyword is explained in detail in the Inheritance block.


# Static Keyword
Static means it  belongs to the class not to an individual object.
Avoid calling the static variables with objects ,the static variables should be accessed in a static way so access them with Class name.
Static variables are shared by different objects and the value is same for all.
## With `static`

Suppose every student belongs to the same college.

```
class Student {
    String name;
    static String college = "KLU";
}
```

Now:

```
Student s1 = new Student();
Student s2 = new Student();
```

Memory becomes:

```
Student Class
-------------
college = "KLU"   <-- only ONE copy

Object s1
---------
name

Object s2
---------
name
```
There is **only one `college` variable**, shared by every object.

If you do

```
Student.college = "IIT";
```

then

```
s1.college -> IIT
s2.college -> IIT
```

Both see the updated value because they're sharing the same variable.

## Static Variables

```
class Student {
    static int count = 0;

    Student() {
        count++;
    }
}
```

```
Student s1 = new Student();
Student s2 = new Student();
Student s3 = new Student();

System.out.println(Student.count);
```

Output:

```
3
```

Every constructor increments the **same** variable.

## Static Methods

A method can also belong to the class.

```
class MathUtil {

    static int square(int x) {
        return x * x;
    }

}
```

Call it like this:

```
MathUtil.square(5);
```

You don't create an object, No

### main () method
```
MathUtil m = new MathUtil();
m.square(5);
```

Instead main() method
```
MathUtil.square(5);
```

because the method belongs to the class itself.


### Note
You can use static variables inside static methods, but you cannot directly use non-static variables inside static methods. This is because non-static variables have different values for different objects. When a static method is called using the class name, an error occurs if you try to access a non-static variable because the static method is not associated with any object. Therefore, Java doesn't know which object's variable it should access.



## Static Methods and Non-Static Variables

### Rule

- A **static method** belongs to the **class**.
- A **non-static variable** belongs to an **object**.
- Therefore, a **static method cannot directly access a non-static variable** because it has no object (`this`) associated with it.
- However, a **static method can access a non-static variable indirectly by using an object reference**.

---

### Example 1: Direct Access (❌ Not Allowed)

```
class Student {

    // Static variable
    static String college = "KLU";

    // Non-static variables
    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    static void display() {
        // ✅ Direct access to static variable
        System.out.println("College: " + college);

        // ❌ Compile-time Errors
        System.out.println(name);
        System.out.println(age);
    }

    public static void main(String[] args) {

        Student s1 = new Student("Santosh", 19);
        Student s2 = new Student("Rahul", 20);

        Student.display();
    }
}
```

---

### Example 2: Indirect Access Using an Object (✅ Allowed)

```
class Student {
    int age = 20;

    static void display() {
        Student s = new Student();
        System.out.println(s.age);   // ✅ Allowed
    }

    public static void main(String[] args) {
        display();
    }
}
```

**Output**

```
20
```

**Reason:**  
Here Java knows to access the `age` variable of object `s`.

---

### Example 3: Passing an Object (✅ Allowed)

```
class Student {
    int age = 20;

    static void display(Student s) {
        System.out.println(s.age);
    }

    public static void main(String[] args) {
        Student obj = new Student();
        display(obj);
    }
}
```

**Output**

```
20
```

---

### Example 4: Static Variable in Static Method (✅ Allowed)

```
class Student {
    static int count = 10;

    static void display() {
        System.out.println(count);   // ✅ Allowed
    }

    public static void main(String[] args) {
        display();
    }
}
```

**Output**

```
10
```

**Reason:**  
Both `count` and `display()` belong to the class.

---

## Why Java Doesn't Allow Direct Access

```
class Student {
    int age;

    static void display() {
        System.out.println(age); // ❌ Which object's age?
    }
}
```

Suppose:

```
Student s1 = new Student();
s1.age = 20;

Student s2 = new Student();
s2.age = 30;
```

Now there are two different values:

```
s1.age = 20
s2.age = 30
```

If Java allowed:

```
System.out.println(age);
```

which value should it print?

- `20`?
- `30`?

Since `display()` has **no object (`this`)**, Java cannot decide. Therefore, it gives a compile-time error.

---

## Interview Note

> **A static method cannot directly access non-static variables because static methods belong to the class, whereas non-static variables belong to objects. Since a static method has no object (`this`), Java doesn't know which object's variable to access. However, it can access non-static variables indirectly through an object reference.**

⭐ **Memory Trick**

- **Static → Class → No object → No `this`**
- **Non-static → Object → Needs an object**
- **No object = No direct access**
- **Object available = Indirect access allowed**

## Why is `main()` static?

```
public static void main(String[] args)
```

The JVM starts your program before creating any objects.

Since there is no object yet, the JVM needs a method it can call directly.

That's why `main()` is `static`.

## Static Block

```
class Demo {

    static {
        System.out.println("Runs first");
    }

    public static void main(String[] args) {
        System.out.println("Main");
    }

}
```

Output:

```
Runs first
Main
```

Static blocks execute only **once** when the class is loaded.

### Note
the class is loaded when you are creating an object, and the static block is only called once because it only gets called when the class is loaded and when you create an object that particular class is loaded, there is something called as the class loader

#### Class Loader
The **Class Loader** is another very important Java concept. It is **not directly part of OOP**, but it's part of how the **JVM works**.

Think of it like this:

> **A Class Loader loads `.class` files into the JVM's memory.**

---

## What happens when you run a Java program?

Suppose you have:

```
class Student {

    static {
        System.out.println("4. Student class loaded (Static Block)");
    }

    Student() {
        System.out.println("5. Student object created (Constructor)");
    }
}

public class Main {

    static {
        System.out.println("2. Main class loaded (Static Block)");
    }

    public static void main(String[] args) {

        System.out.println("3. main() started");

        Student s = new Student();

        System.out.println("6. Program ends");
    }
}
```

When you run it:

```
1. You write Main.java and Student.java
            ↓
2. javac compiles them
            ↓
3. Main.class and Student.class are created
            ↓
4. You run: java Main
            ↓
5. JVM starts
            ↓
6. Class Loader loads Main.class
            ↓
7. JVM verifies and prepares Main.class
            ↓
8. Static variables and static blocks of Main execute
            ↓
9. JVM calls main()
            ↓
10. main() executes
         ↓
11. Student s = new Student();
        ↓
12. Class Loader loads Student.class (if not already loaded)
        ↓
13. JVM initializes Student class (static variables and static blocks)
        ↓
14. Memory is allocated for the object
        ↓
15. Instance variables get default values
        ↓
16. Instance variable initializers execute
        ↓
17. Constructor executes
        ↓
18. Reference to the fully initialized object is assigned to s
```

Notice something:

**The class must be loaded before you can create an object of it.**

---


## What exactly does the Class Loader do?

It:

- Finds the `.class` file.
- Reads the bytecode.
- Loads it into JVM memory.
- Makes it available for execution.

Without the Class Loader, the JVM doesn't even know your class exists.

---    

## Types of Class Loaders

There are **three main class loaders**.

### 1. Bootstrap Class Loader

Loads Java's core classes.

Examples:

```
String
Object
Math
System
ArrayList
```

These come from the JDK itself.

---

### 2. Platform (Extension) Class Loader

Loads platform libraries.

Examples:

```
java.sql
java.xml
javax.*
```

---

### 3. Application (System) Class Loader

Loads **your own classes**.

Example:

```
Student
Employee
Main
Bank
```

Anything you write is usually loaded by the Application Class Loader.

---

---

## Why does `static` come before `main()`?

Suppose you have:

```
class Demo {

    static {
        System.out.println("Static Block");
    }

    public static void main(String[] args) {
        System.out.println("Main");
    }
}
```

Output:

```
Static Block
Main
```

Why?

When the **Class Loader loads the class**, the JVM initializes it. During initialization, **static variables and static blocks are executed once**. Only after that does the JVM invoke the `main()` method.
 
---

## Interview question

**Q: Who loads `String.class`?**

**Answer:** Bootstrap Class Loader.

---

**Q: Who loads your `Student.class`?**

**Answer:** Application (System) Class Loader.

---

## One-line definition

> **A Class Loader is a JVM component responsible for loading `.class` files (bytecode) into memory before the JVM executes them.**
### So who does what?

**Class Loader's job:**

- Find the `.class` file.
- Read the bytecode.
- Load it into JVM memory.

It **does not execute your Java code.**

**JVM's job:**

- Verify the loaded class.
- Allocate memory.
- Run static initialization.
- Call `main()`.
- Execute every Java statement.
## Static Class (Nested Class)

Only **nested classes** can be static.

```
class Outer {

    static class Inner {

    }

}
```

A top-level class cannot be declared `static`.

---

## When should you use `static`?

Use it when something is **common to every object**.

Examples:

- `Math.PI`
- `Math.sqrt()`
- Student college name
- Object counter
- Utility methods
- `main()`

## Quick Summary

| Member            | Belongs To | Copies                      |
| ----------------- | ---------- | --------------------------- |
| Instance variable | Object     | One per object              |
| `static` variable | Class      | One shared copy             |
| Instance method   | Object     | Called using an object      |
| `static` method   | Class      | Called using the class name |

### Variables

|Context|Static Variable|Non-static Variable|
|---|---|---|
|**Static context**|✅|❌ (directly)|
|**Non-static context**|✅|✅|

### Methods

|Context|Static Method|Non-static Method|
|---|---|---|
|**Static context**|✅|❌ (directly)|
|**Non-static context**|✅|✅|
## 1. Static Context → Static Variable ✅

```
class Demo {
    static int age = 20;

    static void show() {
        System.out.println(age);
    }
}
```

**Output**

```
20
```

---

## 2. Static Context → Non-static Variable ❌ (Directly)

```
class Demo {
    int roll = 101;

    static void show() {
        System.out.println(roll); // ERROR
    }
}
```

**Error**

```
non-static variable roll cannot be referenced from a static context
```

---

## 3. Static Context → Non-static Variable ✅ (Using an object)

```
class Demo {
    int roll = 101;

    static void show() {
        Demo d = new Demo();
        System.out.println(d.roll);
    }
}
```

**Output**

```
101
```

---

## 4. Non-static Context → Static Variable ✅

```
class Demo {
    static int age = 20;

    void display() {
        System.out.println(age);
    }
}
```

**Output**

```
20
```

---

## 5. Non-static Context → Non-static Variable ✅

```
class Demo {
    int roll = 101;

    void display() {
        System.out.println(roll);
    }
}
```

**Output**

```
101
```

---

## 6. Static Context → Static Method ✅

```
class Demo {

    static void hello() {
        System.out.println("Hello");
    }

    static void show() {
        hello();
    }
}
```

**Output**

```
Hello
```

---

## 7. Static Context → Non-static Method ❌ (Directly)

```
class Demo {

    void hello() {
        System.out.println("Hello");
    }

    static void show() {
        hello(); // ERROR
    }
}
```

**Error**

```
non-static method hello() cannot be referenced from a static context
```

---

## 8. Static Context → Non-static Method ✅ (Using an object)

```
class Demo {

    void hello() {
        System.out.println("Hello");
    }

    static void show() {
        Demo d = new Demo();
        d.hello();
    }
}
```

**Output**

```
Hello
```

---

## 9. Non-static Context → Static Method ✅

```
class Demo {

    static void hello() {
        System.out.println("Hello");
    }

    void display() {
        hello();
    }
}
```

**Output**

```
Hello
```

---

## 10. Non-static Context → Non-static Method ✅

```
class Demo {

    void hello() {
        System.out.println("Hello");
    }

    void display() {
        hello();
    }
}
```

> **A non-static context can access everything. A static context can directly access only static members.**

That single rule covers both **variables** and **methods**.


# Naming conventions

**Naming conventions** are **standard rules for naming classes, variables, methods, packages, constants, etc.** They are not enforced by Java, but every Java developer follows them to make code readable.

## 1. Class Names → Pascal Case

- First letter of every word is capitalized.

✅ Good

```
class Student { }
class BankAccount { }
class EmployeeDetails { }
```

❌ Bad

```
class student { }
class bank_account { }
class employee_details { }
```

---

## 2. Method Names → camelCase

- First word starts with lowercase.
- Every next word starts with uppercase.

✅ Good

```
getName()
calculateSalary()
displayStudent()
```

❌ Bad

```
GetName()
calculate_salary()
DisplayStudent()
```

---

## 3. Variable Names → camelCase

✅ Good

```
int age;
String firstName;
double accountBalance;
```

❌ Bad

```
int Age;
String First_Name;
```

---

## 4. Constants (`static final`) → UPPER_CASE

```
static final double PI = 3.14159;
static final int MAX_SIZE = 100;
static final String COLLEGE_NAME = "KLU";
```

---

## 5. Package Names → all lowercase

```
com.amazon.payment
java.util
java.io
org.springframework.boot
```

❌ Don't write

```
Com.Amazon.Payment
Java.Util
```

---

## 6. Interface Names → PascalCase

```
interface Animal { }

interface Runnable { }

interface Printable { }
```

---

## 7. Enum Names → PascalCase

```
enum Day {
    MONDAY,
    TUESDAY,
    WEDNESDAY
}
```

The **enum name** is PascalCase, while the **enum constants** are uppercase.

---

## 8. Object Names → camelCase

```
Student student1 = new Student();
Student student2 = new Student();

Scanner sc = new Scanner(System.in);
```

---

## 9. File Name

The file name must match the **public class name**.

```
public class Student {
}
```

File:

```
Student.java
```

---

## Summary Table

| Element                   | Convention | Example                        |
| ------------------------- | ---------- | ------------------------------ |
| Class                     | PascalCase | `Student`, `BankAccount`       |
| Interface                 | PascalCase | `Runnable`, `Printable`        |
| Enum                      | PascalCase | `Day`, `Color`                 |
| Method                    | camelCase  | `getName()`, `display()`       |
| Variable                  | camelCase  | `firstName`, `studentAge`      |
| Object                    | camelCase  | `student`, `scanner`           |
| Package                   | lowercase  | `java.util`, `com.company.app` |
| Constant (`static final`) | UPPER_CASE | `MAX_SIZE`, `PI`               |
# Packages
## Packages in Java

A **package** is a way of **grouping related classes, interfaces, enums, and sub-packages together**.

Think of it as a **folder** on your computer.

Just as folders organize files, **packages organize Java classes**.

---

## Why are Packages Used?

Packages help to:

- Organize code.
- Avoid naming conflicts.
- Provide access protection.
- Make projects easier to maintain.
- Group related classes together.

---

## Real-Life Analogy

Imagine your computer:

```
Documents
│
├── Photos
├── Movies
├── Music
└── Projects
```

Similarly, in Java:

```
com
│
└── company
    │
    ├── employee
    │      Employee.java
    │      Manager.java
    │
    ├── student
    │      Student.java
    │      Marks.java
    │
    └── library
           Book.java
```

Each folder is a **package**.

---

## Without Packages

Suppose you have:

```
Student.java
Student.java
Student.java
```

Which one is which?

Java wouldn't know.

---

## With Packages

```
college.student.Student
school.student.Student
company.student.Student
```

Now every class has a unique name.

## Declaring a Package

The **first line** of the Java file declares the package.

```
package com.company.employee;

public class Employee {

}
```

This means the `Employee` class belongs to the package:

```
com.company.employee
```
## Importing a Package

Suppose:

```
com.company.employee.Employee
```

To use it in another class:

```
import com.company.employee.Employee;
```

Now you can write:

```
Employee e = new Employee();
```
## Without Import

You must write the complete name.

```
com.company.employee.Employee e =
new com.company.employee.Employee();
```

## Built-in Packages

Java already provides many packages.

Some common ones are:

|Package|Purpose|
|---|---|
|`java.lang`|Basic classes (`String`, `Math`, `System`, `Object`)|
|`java.util`|Collections, Scanner, Random|
|`java.io`|File handling|
|`java.sql`|Database connectivity|
|`java.net`|Networking|
|`java.time`|Date and Time API|

---

## Example

```
import java.util.Scanner;
```

Here

- `java` → package
- `util` → sub-package
- `Scanner` → class

---

## Types of Packages

### 1. Built-in Packages

Provided by Java.

Examples:

- `java.util`
- `java.io`
- `java.net`
- `java.time`

---

### 2. User-defined Packages

Created by programmers.

Example:

```
package college.student;
```

---

## Package Naming Convention

Packages are usually written in **lowercase**.

Example:

```
com.google
com.amazon
com.microsoft
org.apache
```

---

## Relationship Between Packages and Classes

```
Package
│
├── Class A
├── Class B
├── Class C
└── Interface D
```

A package can contain:

- Classes
- Interfaces
- Enums
- Sub-packages

---

## Default Package

If you don't write a package statement:

```
public class Student {

}
```

the class belongs to the **default package**.

It has no package name.

---

## Common Imports

```
import java.util.*;
```

`java.util.*`-Imports all classes inside

the `*` is used when  you want to import all files from that particular package, it only imports files which are classes so when you wont mention the sub package which are stored as folders (util) and do something like this `import java.*;` the classes won't be imported.

Example:

- Scanner
- Array List
- LinkedList
- HashMap
- HashSet

---

## Fully Qualified Name (FQN)

Every Java class has a complete name.

Example:

```
java.util.Scanner
```

where:

- `java.util` → package
- `Scanner` → class

---


#  Access modifiers

Access modifiers  control who can access a class, variable ,method or a  constructor.

Imagine you have a house 
some rooms are open to everyone.
some are only for family
some are only for you

## Private
The most restrictive modifier
only same class can access it
```
class Student {

    private int age = 20;

    void display() {
        System.out.println(age);
    }

}
```
works  because display () is inside the main class
## Default(Package-private)
If you don't write anything  it will  be considered as default.
```
class Student {

    int age;

}
```
notice there is no keyword this is called as default access

```
college
│
├── Student.java
└── Test.java
```
so here a variable in the student class can be accessed by the class test.

## Public
Everyone can access it
any package and any class ,it is made public when it useful for everyone.

## Protected
### Definition

A `protected` member can be accessed:

- Within the **same class**
- By **all classes in the same package**
- By **subclasses**, even if they are in a different package
- **Not** by non-subclasses in a different package

---

## Access Rules

### 1. Same Class

✔ Accessible

### 2. Same Package

✔ Accessible, even without inheritance

### 3. Different Package + Subclass

✔ Accessible through inheritance

### 4. Different Package + No Inheritance

❌ Not accessible

The actual rule is:

> **The class accessing the `protected` member must itself be a subclass of the class that declares the `protected` member.**



|                                    | **Private** | **Protected** | **Public** | **Default** |
| ---------------------------------- | :---------: | :-----------: | :--------: | :---------: |
| **Same class**                     |      ✓      |       ✓       |     ✓      |      ✓      |
| **Same package subclass**          |      ✗      |       ✓       |     ✓      |      ✓      |
| **Same package non-subclass**      |      ✗      |       ✓       |     ✓      |      ✓      |
| **Different package subclass**     |      ✗      |       ✓       |     ✓      |      ✗      |
| **Different package non-subclass** |      ✗      |       ✗       |     ✓      |      ✗      |
## Note
### 1)In java a top level class can only be public or default(package-private)
- ✅ `public`
- ✅ _default_ (package-private, i.e., no modifier)

You **cannot** declare a top-level class as:

- ❌ `protected`
- ❌ `private`

Why?
protected is only meaningful only in the context of inheritance. A top level class is not a member of another class so protected doesn't apply.

However, nested(Inner) classes can be protected
```
public class Outer {

    protected class Inner {   // ✅ Valid
    }
}
```

### 2)In java a top level child class can only be  public or default(package-private).

```
class Parent {
}

protected class Child extends Parent { // ❌ Invalid
}

private class Child extends Parent {   // ❌ Invalid
}
```

However 
If the child is inside another class then it can be default, public protected and private.
```
public class Parent {

    protected class Child extends Parent {  // ✅ Valid
    }

    private class AnotherChild extends Parent { // ✅ Valid
    }
}
```

## Access Modifiers with constructors

Access modifiers control **where a constructor can be accessed and from where an object of a class can be created.**

Java provides four levels of access for constructors:

1. `public`
    
2. `private`
    
3. `protected`
    
4. Default (package private)


### **1. Public Constructor**

- A `public` constructor can be accessed from anywhere.

- Objects can be created from the same class, same package, or different packages.

```
class Student {

    public Student() {
        System.out.println("Public Constructor");
    }
}

public class Main {
    public static void main(String[] args) {

        Student s = new Student();

    }
}
```



### 2.Private Constructor
- A `private` constructor can only be accessed within the same class.
    
- It cannot be directly accessed from another class, even if both classes belong to the same package.
    
- It prevents other classes from directly creating objects using `new`.
    
- Commonly used in the Singleton Design Pattern and Utility Classes.

```
class Student {

    private Student() {
        System.out.println("Private Constructor");
    }

    public static void createObject() {
        Student s = new Student();
    }
}

public class Main {
    public static void main(String[] args) {

        Student.createObject();

    }
}
```

**Use:** When you want to restrict object creation from outside the class.


### **3. Protected Constructor**

- A `protected` constructor can be accessed:
    
    1. Within the same class.
        
    2. By other classes within the same package.
        
    3. By subclasses in different packages through inheritance.
        
    
- A non-subclass in a different package cannot directly access it.

#### **Example : Accessing from a different package through inheritance**

**Project structure:**

```
Project
│
├── package1
│   └── Parent.java
│
└── package2
    ├── Child.java
    └── Main.java
```

**1. Parent.java (package1)**

```
package package1;

public class Parent {

    protected Parent() {
        System.out.println("Parent Constructor Called");
    }
}
```

**2. Child.java (package2)**

```
package package2;

import package1.Parent;

public class Child extends Parent {

    public Child() {
        super();
        System.out.println("Child Constructor Called");
    }
}
```

**3. Main.java (package2)**

```
package package2;

public class Main {

    public static void main(String[] args) {

        Child obj = new Child();

    }
}
```

**Output:**

```
Parent Constructor Called
Child Constructor Called
```

### **4. Default Constructor (No Access Modifier/Package private)**

- When no access modifier is specified, the constructor gets default (package-private) access.
    
- It can be accessed only within the same package.
    
- It cannot be directly accessed from a different package unless access is provided through another mechanism.
    

**Example:**

```
class Student {

    Student() {
        System.out.println("Default Constructor");
    }
}
```

**Use:** When you want object creation to be restricted to classes within the same package.




















































# Inheritance

Inheritance is the mechanism by which one class(child's) inherits the properties of  another class(parent's) so instead  of  writing the same code again the  child class reuses the existing properties of parent class it can add its own features as well.

**Syntax**

```
class Parent {
    // variables and methods
}

class Child extends Parent {
    // additional variables and methods
}
```

The keyword **`extends`** is used to inherit a class.

## Why is Inheritance Used?
reuse existing code
avoid code duplication
improve maintainability
build relationship between classes
support run time polymorphism

A **Parent Class** (also called a **Superclass** or **Base Class**) is the class whose properties and methods are inherited.

Example:

```
class Animal {

    void eat() {
        System.out.println("Animal is eating");
    }

}
```

Here, `Animal` is the parent class.

## Child Class (Subclass)

A **Child Class** (also called a **Subclass** or **Derived Class**) inherits the members of the parent class and can also have its own members.

Example:

```
class Dog extends Animal {

    void bark() {
        System.out.println("Dog is barking");
    }

}
```

Here:

- `Dog` is the child class.
- `Dog` automatically gets access to the `eat()` method.

## Code Reusability

Without inheritance:

```
Animal
-------
eat()

Dog
----
eat()
bark()

Cat
----
eat()
meow()
```

The `eat()` method would have to be written multiple times.

With inheritance:

```
          Animal
             |
      ----------------
      |              |
     Dog            Cat
```

- `Animal` contains `eat()`.
- `Dog` inherits `eat()` and adds `bark()`.
- `Cat` inherits `eat()` and adds `meow()`.

The common code is written only once.


## Real-World Examples

### Example 1

```
Vehicle
│
├── Car
├── Bike
└── Truck
```

Every vehicle can:

- Start
- Stop
- Accelerate

Each subclass can also have its own unique behavior.

---

### Example 2

```
Person
│
├── Student
├── Teacher
└── Employee
```

Common properties:

- Name
- Age
- Address

Specific properties:

Student

- Roll Number
- Branch

Teacher

- Subject
- Salary

Employee

- Employee ID
- Department

---

### Example 3

```
Animal
│
├── Dog
├── Cat
└── Lion
```

Common behavior:

- Eat
- Sleep
- Breathe

Unique behavior:

Dog

- Bark

Cat

- Meow

Lion

- Roar

## NOTE
- Inheritance allows one class to inherit the members of another class.
- The `extends` keyword is used for inheritance.
- Parent class = Superclass = Base class.
- Child class = Subclass = Derived class.
- Inheritance represents an **IS-A** relationship.
- Java supports **single inheritance** for classes (one parent class per child class).
- Inherited members include accessible fields and methods, but **constructors are not inherited** (though a child constructor can call a parent constructor using `super()`

### What gets inherited
   
  Public variables and public methods
  Protected variables and methods
  Package-private Variables and methods
  Static variables and  methods are inherited

### Not inherited
Private variables and private methods
Static blocks and constructors

 Constructors are not inherited because they are used only to initialize the class when they are declared.

##  Types of Inheritance

Inheritance can be classified into different types based on how classes are related.

Java supports **Single**, **Multilevel**, and **Hierarchical** inheritance using classes.

Java **does not support Multiple and Hybrid inheritance using classes**.  
### 1. Single Inheritance

A child class inherits from only one parent class.

```
A
│
B
```

- `A` → Parent Class
- `B` → Child Class

#### Example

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

Here,

- Dog inherits from Animal.
- Dog can access the inherited `eat()` method and its own `bark()` method.
### 2. Multilevel Inheritance

A class inherits from another child class.

```
A
│
B
│
C
```

- `A` → Grandparent
- `B` → Parent
- `C` → Child

#### Example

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

class Puppy extends Dog {

    void play() {
        System.out.println("Playing");
    }

}
```

The `Puppy` class inherits:

- `play()` from itself
- `bark()` from `Dog`
- `eat()` from `Animal`

### 3. Hierarchical Inheritance

Multiple child classes inherit from the same parent.

```
      A
    / | \
   B  C  D
```

#### Example

```
class Animal {

    void eat() {
        System.out.println("Eating");
    }

}

class Dog extends Animal {

}

class Cat extends Animal {

}

class Lion extends Animal {

}
```

Every child inherits:

- `eat()`

Each child may also have its own properties

### 4.Multiple Inheritance (Not Supported Using Classes)
```
A      B
 \    /
   C
```

```
class A {

}

class B {

}

class C extends A, B {   // ❌ Compile-time Error

}

```

#### Why doesn't  java support multiple inheritance?

The primary reason is the diamond pattern
```
      B   C
       \ /
        D
```

```
class B {
    void display() {
        System.out.println("B");
    }
}

class C {
    void display() {
        System.out.println("C");
    }
}

class D extends B, C {   // Assume Java allowed this
}
```

#### What would happen if Java allowed this?

If you wrote:

```
D obj = new D();
obj.display();
```

The compiler would ask:

> **Which `display()` should I call?**

- `B.display()`?
- `C.display()`?

There is **ambiguity** because both parent classes define the same method with the same signature.

```
      B   C
       \ /
        D
Both B and C have display()
```

The compiler has no rule to decide automatically.

### 5. Hybrid Inheritance

Hybrid inheritance is a combination of two or more inheritance types.

Example:

```
          A
        /   \
       B     C
       │
       D
```

This combines:

- Hierarchical inheritance
- Multilevel inheritance

---

#### Is Hybrid Inheritance Supported?

Using **classes**,

❌ No.

Because hybrid inheritance includes **multiple inheritance**, which Java does not allow.

---

#### Can Hybrid Inheritance Be Achieved?

Yes.
Java achieves multiple inheritance through **interfaces**. so then hybrid can be achieved




##  Constructors in Inheritance

Constructors play a special role in inheritance. Although **constructors are not inherited**, whenever a child object is created, the **parent constructor always executes first**, followed by the child constructor.

This process is known as **constructor chaining**.


---

### Constructor Chaining

**Constructor chaining** is the process where constructors are executed from the **topmost parent class down to the child class** during object creation.

Every constructor calls another constructor until the topmost parent constructor is reached.

Java achieves this using the **`super()`** keyword.

### Why Constructor Chaining?

A child object contains both:

- Parent members
- Child members

Before the child can initialize its own part, the parent part must be initialized first.

Therefore,

**Parent Constructor**  
↓  
**Child Constructor**


### Parent Constructor

The constructor of the parent class is always executed before the child's constructor.

Example:

```
class Parent {

    Parent() {
        System.out.println("Parent Constructor");
    }

}

class Child extends Parent {

    Child() {
        System.out.println("Child Constructor");
    }

}
```

Output

```
Parent Constructor
Child Constructor
```

### Child Constructor

The child constructor executes **only after** the parent constructor has finished.

During object creation:

```
Child obj = new Child();
```

Execution order:

```
Memory Allocation
        ↓
Parent Constructor
        ↓
Child Constructor
        ↓
Reference Assigned
```


### Parameterized Constructor

Suppose the parent has only a parameterized constructor.

```
class Parent {

    Parent(int x) {
        System.out.println(x);
    }

}
```

This will not compile:

```
class Child extends Parent {

    Child() {

    }

}
```

Reason:

Java automatically inserts:

```
super();
```

But the parent **does not have** a no-argument constructor.

Compile-time Error.

Correct way:

```
class Child extends Parent {

    Child() {

        super(10);

    }
    
}
```

### Constructor Execution Order

Suppose Multiple level inheritance 

```
A
│
B
│
C
```
Constructors:

```
A()

B()

C()
```

Object Creation:
Object Creation:

```
C obj = new C();
```

Execution order:

```
Memory Allocation
        ↓
A()
        ↓
B()
        ↓
C()
        ↓
Reference Assigned
```

### Constructor Chaining with this()

Example:

```
class Child extends Parent {

    Child() {

        this(10);

    }

    Child(int x) {

        super();

    }

}
```

Execution:

```
Child()
      ↓
this(10)
      ↓
Child(int)
      ↓
super()
      ↓
Parent()
```

Eventually,

every constructor chain reaches a parent constructor.
### Rules of Constructor Chaining

### Rule 1

Every constructor calls another constructor.

---

### Rule 2

If you don't write `super()`, Java inserts it automatically.

---

### Rule 3

If you write `this()`, Java does **not** insert `super()` into that constructor.

Instead,

the constructor called through `this()` must eventually call `super()`.
### Rule 4

`this()` and `super()` cannot appear together in the same constructor.

❌ Invalid

```
Child() {

    this(10);

    super();

}
```

### Why Parent Constructor Executes First

A child object consists of:

```
+----------------------+
| Parent Members       |
+----------------------+
| Child Members        |
+----------------------+
```

The parent portion must be initialized before the child portion.

Hence,

```
Parent Constructor
        ↓
Child Constructor
```

---

### Constructors are NOT Inherited

```
class Parent {

    Parent() {

    }

}

class Child extends Parent {

}
```

The child does **not** inherit `Parent()`.

Instead,

the child constructor **calls** it using:

```
super();
```

---

### Complete Execution Flow

```
Child obj = new Child();
```

JVM Flow

```
Class Loading
        ↓
Static Initialization
        ↓
Memory Allocation
        ↓
Default Values
        ↓
Instance Variable Initialization
        ↓
Parent Constructor
        ↓
Child Constructor
        ↓
Reference Assigned
```

---

### Summary Table

| Situation                                           | Result                                        |
| --------------------------------------------------- | --------------------------------------------- |
| Parent constructor executes first                   | ✅ Yes                                         |
| Child constructor executes first                    | ❌ No                                          |
| Constructors are inherited                          | ❌ No                                          |
| Child constructor can call parent constructor       | ✅ Yes (`super()`)                             |
| Java inserts `super()` automatically                | ✅ If not written                              |
| `super()` first statement                           | ✅ Mandatory                                   |
| `this()` and `super()` together in same constructor | ❌ Not Allowed                                 |
| Parent has only parameterized constructor           | Child must explicitly call `super(arguments)` |
### `super` Keyword

The **`super`** keyword is a reference variable used inside a child class to refer to the **immediate parent class**.

It is mainly used for:

- Calling the parent constructor.
- Accessing parent variables.
- Calling parent methods.

---

#### What is `super`?

`super` refers to the **immediate parent class** of the current object.

Example:

```
        Parent
           ↑
        Child
```

Inside `Child`:

- `this` → Current (Child) object
- `super` → Parent part of the current object

> **Important:** `super` does **not** refer to a separate parent object. It refers to the **parent portion of the current child object**.

#### Uses of `super`

1. Calling the parent constructor.
2. Calling a parameterized parent constructor.
3. Accessing parent variables.
4. Calling parent methods.

#### 1. Calling Parent Constructor

Syntax

```
super();
```

Used to call the parent's no-argument constructor.

Example

```
class Parent {

    Parent() {
        System.out.println("Parent Constructor");
    }

}

class Child extends Parent {

    Child() {

        super();

        System.out.println("Child Constructor");

    }

}
```

Output

```
Parent Constructor
Child Constructor
```

---

#### Important Rules

- `super()` must always be the **first statement**.
- If you don't write it, Java inserts it automatically.
- It can only be used inside a constructor.

#### 2. Calling Parameterized Parent Constructor

Syntax

```
super(10);
```

Example

```
class Parent {

    Parent(int x) {
        System.out.println(x);
    }

}

class Child extends Parent {

    Child() {

        super(10);

        System.out.println("Child");

    }

}
```

Output

```
10
Child
```
#####  Note:
if there is no default parent constructor
If the child constructor is

```
Child() {

}
```

Java inserts

```
super();
```

Compile-time Error.

#### 3. Accessing Parent Variables

Suppose both parent and child contain the same variable.

```
class Parent {

    int x = 10;

}

class Child extends Parent {

    int x = 20;

}
```

Inside the child

```
System.out.println(x);
```

prints

```
20
```

To access the parent's variable

```
System.out.println(super.x);
```

Output

```
10
```

#### Can `super` Access Static Members?

Yes.

```
class Parent {

    static int x = 10;

}
```

```
System.out.println(super.x);
```

Works.

However, the recommended way is

```
Parent.x
```

because static members belong to the class.

---

#### Can `super` Be Used in Static Methods?

❌ No.

Example

```
static void display() {

    super.show();

}
```

Compile-time Error.

Reason:

Static methods have no current object (`this`), therefore there is no parent reference (`super`).

---

#### Can `super()` Be Used in Methods?

❌ No.

```
void display() {

    super();

}
```

Compile-time Error.

`super()` is a constructor call, so it is valid only inside constructors.

---

#### Can `super()` and `this()` Be Together?

❌ No.

```
Child() {

    this(10);

    super();

}
```

Compile-time Error.

Reason:

Both must be the **first statement**.

---

#### Constructor Chaining Using `super`

Suppose

```
A
│
B
│
C
```

Constructors

```
A()

B()

C()
```

Object creation

```
new C();
```

Execution

```
Memory Allocation
        ↓
A()
        ↓
B()
        ↓
C()
```

Every constructor reaches its parent through `super()`.

#### `this` vs `super`

| `this`                                               | `super`                                                      |
| ---------------------------------------------------- | ------------------------------------------------------------ |
| Refers to the current object                         | Refers to the immediate parent portion of the current object |
| Calls another constructor in the same class          | Calls a constructor of the parent class                      |
| Accesses current class variables                     | Accesses parent variables                                    |
| Calls current class methods                          | Calls parent methods                                         |
| Used when referring to the current class             | Used when referring to the parent class                      |
| Cannot be used in static methods                     | Cannot be used in static methods                             |
| `this()` calls another constructor in the same class | `super()` calls a parent constructor                         |

---

#### `this()` vs `super()`

|`this()`|`super()`|
|---|---|
|Calls another constructor in the same class|Calls a parent constructor|
|Constructor chaining within the same class|Constructor chaining across inheritance|
|Must be the first statement|Must be the first statement|
|Cannot appear with `super()`|Cannot appear with `this()`|

---

### Summary Table

| Use                              | Syntax                                                        |
| -------------------------------- | ------------------------------------------------------------- |
| Parent constructor               | `super();`                                                    |
| Parameterized parent constructor | `super(value);`                                               |
| Parent variable                  | `super.variable;`                                             |
| Parent method                    | `super.method();`                                             |
| Parent static variable           | `super.variable` _(works but `Parent.variable` is preferred)_ |
| Parent static method             | `super.method()` _(works but `Parent.method()` is preferred)_ |


## Object Class
the object class is one of the most fundamental classes in java because it is the root of java's class hierarchy.

### What is object class

Object is a predefined  class available in the java. Lang package
```
public class Object
{
}
```

Every Java class directly or indirectly inherits from `Object`, unless it is an interface or another special type.

Consider:
```
class Animal {
}

class Dog extends Animal {
}
```

You didn't explicitly extend `Object`, but Java treats your class as though you wrote:

```
class Animal extends Object {
}

class Dog extends Animal {
}

```

The inheritance hierarchy becomes:

**Object**

Root class

**Animal**

**Dog**

**Important:** Java classes have a common superclass: `Object`.
### **2. Why does Java need the Object class?**

Imagine Java didn't have a common parent class.

You would have:

```
class Student {
}

class Employee {
}

class Animal {
}
```

There would be no common superclass through which Java could treat all these class instances uniformly.

With `Object`, you can write:

```
Object a = new Student();
Object b = new Employee();
Object c = new Animal();
```

All three are valid because each class ultimately inherits from `Object`.

This is an example of **upcasting** and enables generic object handling.

For example:
```
Object obj = "Hello";

System.out.println(obj.toString());
```
The reference type is `Object`, but the actual object is a `String`.
### **3. Methods of the Object class**

These are the methods you should know for interviews.

| Method               | Purpose                                      |
| -------------------- | -------------------------------------------- |
| `toString()`         | Returns a string representation of an object |
| `equals(Object obj)` | Checks logical equality                      |
| `hashCode()`         | Returns an object's hash code                |
| `getClass()`         | Returns the runtime class of an object       |
| `clone()`            | Creates a copy of an object                  |
| `finalize()`         | Legacy finalization method; deprecated       |
| `wait()`             | Makes a thread wait                          |
| `notify()`           | Wakes one waiting thread                     |
| `notifyAll()`        | Wakes all waiting threads                    |

####  `toString()` **method**

This method returns a string representation of an object.

Every Java class inherits it from `Object`.
Example:

```
class Student {
    int id = 101;
    String name = "Santosh";
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student();

        System.out.println(s.toString());
    }
}
```

You might expect something like:

```
101 Santosh
```

But the default output looks similar to:

```
Student@5acf9800
```
Why?

Because the default implementation of `Object.toString()` returns a string containing:

- The runtime class name.
    
- The `@` symbol.
    
- The hexadecimal representation of the object's hash code.
 

Conceptually, its implementation is:

```
public String toString() {
    return getClass().getName() + "@" +
           Integer.toHexString(hashCode());
}
```

##### **Why override** `toString()`**?**

Because the default output isn't very useful when debugging or displaying objects.

```
class Student {
    int id = 101;
    String name = "Santosh";

    @Override
    public String toString() {
        return "ID: " + id + ", Name: " + name;
    }
}
```

Now:

```
Student s = new Student();

System.out.println(s);
```

Output:

```
ID: 101, Name: Santosh
```

Notice something interesting:

```
System.out.println(s);
```

automatically calls:

```
System.out.println(s.toString());
```

when `s` is a non-null object.

**Interview takeaway:** Override `toString()` to provide a meaningful textual representation of an object.

Note: If you even try to print a reference variable it calls to obj.tostring() method and
the default implementation of `Object.toString()` returns a string containing:

- The runtime class name.
    
- The `@` symbol.
    
- The hexadecimal representation of the object's hash code.

#### `equals()` **method**

This is probably one of the most important methods in the entire `Object` class.

First, understand the problem.

```
class Student {
    int id;

    Student(int id) {
        this.id = id;
    }
}
```

Now create two objects:

```
Student s1 = new Student(101);
Student s2 = new Student(101);

System.out.println(s1 == s2);
```

Output:

```
false
```

Why?

Because `==` compares object references.

Although both objects contain the same `id`, they are two separate objects.

Now try:

```
System.out.println(s1.equals(s2));
```

You might expect `true`, but it actually returns:

```
false
```

Why?

Because the default implementation of `equals()` in `Object` compares references, just like `==`.

##### **How do we solve this?**

We override `equals()`.

```
class Student {
    int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj)
            return true;

        if (obj == null)
            return false;

        if (getClass() != obj.getClass())
            return false;

        Student other = (Student) obj;

        return this.id == other.id;
    }
}
```

Now:

```
Student s1 = new Student(101);
Student s2 = new Student(101);

System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

Output:

```
false
true
```

##### **Understand every line**

**1.**

```
if (this == obj)
    return true;
```

If both references point to the same object, they are obviously equal.

**2.**

```
if (obj == null)
    return false;
```

A non-null Student object cannot be logically equal to null.

**3.**

```
if (getClass() != obj.getClass())
    return false;
```

Checks whether both objects belong to exactly the same runtime class.

**4.**

```
Student other = (Student) obj;
```

Converts the `Object` reference into a `Student` reference.

This is Downcasting.

**5.**

```
return this.id == other.id;
```

Finally, compare the actual data.

##### `==` **vs** `equals()`

| `==`                                   | `equals()`                           |
| -------------------------------------- | ------------------------------------ |
| Operator                               | Method                               |
| Compares references for objects        | Compares according to implementation |
| Primitive values are compared directly | Not applicable to primitive types    |

Remember: `equals()` does not automatically compare object contents. You must override it to define logical equality.

| Comparison              | What it compares by default   |
| ----------------------- | ----------------------------- |
| `==` between objects    | References                    |
| `Object.equals()`       | References                    |
| `String.equals()`       | String contents               |
| Custom class `equals()` | References, unless overridden |
#### `hashCode()` **method**

Now we get to an important connection.

What is a hash code?

A hash code is an integer value returned by an object's `hashCode()` method.

```
Student s = new Student(101);

System.out.println(s.hashCode());
```

Example output:

```
1523554304
```

The actual value can differ between executions and objects.

##### **Why do we need hash codes?**

Consider a `HashMap`:

```
HashMap<Student, String> map = new HashMap<>();

Student s1 = new Student(101);
Student s2 = new Student(101);

map.put(s1, "Santosh");

System.out.println(map.get(s2));
```

What should happen if `s1` and `s2` represent the same student?

Ideally, the result should be:

```
Santosh
```

But if you override only `equals()` and leave the default `hashCode()`, the result may be:

```
null
```

Why?

Because hash-based collections use both `hashCode()` and `equals()`.

The simplified process is:
```
**HashMap receives a key**

**1. hashCode()**

Determines the hash/bucket location

**2. equals()**

Checks equality against keys in the relevant bucket

**Find the matching key**
```
##### **The most important contract of** `hashCode()`

Java specifies:

1. If two objects are equal according to `equals()`, they **must have the same hash code**.
    
2. If two objects have the same hash code, they do not necessarily have to be equal.
    
3. An object's hash code should remain consistent during an execution as long as the information used in equality comparisons hasn't changed.
    

This is a crucial interview distinction:

```
Same equals() result (true)
          ↓
Same hashCode() is mandatory

Same hashCode()
          ↓
Does NOT guarantee equals() is true
```

##### **Correct implementation**

```
import java.util.Objects;

class Student {
    int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj)
            return true;

        if (!(obj instanceof Student))
            return false;

        Student other = (Student) obj;

        return this.id == other.id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}
```

Now:

```
Student s1 = new Student(101);
Student s2 = new Student(101);

System.out.println(s1.equals(s2));
System.out.println(s1.hashCode() == s2.hashCode());
```

Output:

```
true
true
```

**Interview rule: Whenever you override** `equals()`**, you should also override** `hashCode()`**.**

####  `getClass()` **method**

This method returns the actual runtime class of an object.

Example:

```
class Animal {
}

class Dog extends Animal {
}

public class Main {
    public static void main(String[] args) {

        Animal a = new Dog();

        System.out.println(a.getClass());
    }
}
```

Output:

```
class Dog
```

Notice:

```
Animal a = new Dog();
```

- Reference type = `Animal`
    
- Actual object type = `Dog`
    

`getClass()` returns the actual runtime class, not the reference type.

##### `getClass()` **vs** `instanceof`

```
Animal a = new Dog();

System.out.println(a.getClass() == Dog.class);
System.out.println(a instanceof Animal);
System.out.println(a instanceof Dog);
```

Output:

```
true
true
true
```
Difference:

- `getClass()` gives the exact runtime class.
    
- `instanceof` checks whether the object is an instance of a type or its subtype.




For example:

```
class Animal {}
class Dog extends Animal {}

Animal a = new Dog();

System.out.println(a instanceof Animal); // true
System.out.println(a.getClass() == Animal.class); // false
```

##### **Important interview fact**

`getClass()` is a `final` method in `Object`, so you cannot override it.

#### `clone()` **method**

This method is used to create a copy of an object.


Consider:

```
class Student implements Cloneable {

    int id = 101;
}
```

To clone:

```
Student s1 = new Student();

Student s2 = (Student) s1.clone();
```

However, there's an important issue.

`Object.clone()` is protected, so you generally expose it through a public method in your class.

A complete example:

```
class Student implements Cloneable {

    int id = 101;

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}
```

Then:

```
Student s1 = new Student();

Student s2 = (Student) s1.clone();

System.out.println(s1.id);
System.out.println(s2.id);
```

Output:

```
101
101
```

##### **What is** `Cloneable`**?**

`Cloneable` is a marker interface.

It doesn't contain methods.

It tells `Object.clone()` that cloning of this object's class is permitted.

Without implementing `Cloneable`, calling `super.clone()` normally throws:

```
CloneNotSupportedException
```

##### **Shallow Copy vs Deep Copy**

This is an important interview topic associated with cloning.

Suppose:

```
class Address {
    String city;
}

class Student implements Cloneable {

    int id;
    Address address;

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}
```

When `super.clone()` runs, it performs a **shallow copy**.


![[Pasted image 20261206204801.png]]



The primitive fields are copied, but reference fields are copied as references. Both objects point to the same `Address`.

A **deep copy** creates separate copies of the referenced mutable objects as well.

|Shallow copy|Deep copy|
|---|---|
|Copies field values|Copies field values and nested mutable objects|
|Reference fields point to the same objects|Reference fields point to separately copied objects|
|Changes to shared nested objects affect both|Changes to copied nested objects are independent|

In modern Java, copy constructors or explicit copy methods are often preferred over `Object.clone()`.

####  `wait()`**,** `notify()` **and** `notifyAll()`

These methods are related to **multithreading and inter-thread communication**.

All three belong to the `Object` class.

Why are they in `Object` instead of `Thread`?

Because every Java object can act as a monitor lock, allowing threads to coordinate using that object's monitor.

##### **A.** `wait()`

Makes the current thread wait until another thread notifies it (or it is otherwise interrupted or the wait times out).

```
synchronized (obj) {
    obj.wait();
}
```

##### **B.** `notify()`

Wakes up one thread waiting on that object's monitor.

```
synchronized (obj) {
    obj.notify();
}
```

##### **C.** `notifyAll()`

Wakes up all threads waiting on that object's monitor.

```
synchronized (obj) {
    obj.notifyAll();
}
```

##### **Important rules**

1. These methods must be called while the current thread owns the object's monitor, normally inside a `synchronized` block or method.
    
2. Otherwise, Java throws `IllegalMonitorStateException`.
    
3. `wait()` releases the object's monitor while waiting.
    
4. `sleep()` does not release a monitor that the thread already owns.
    
5. After notification, a waiting thread must reacquire the monitor before continuing.


##### `wait()` **vs** `sleep()`

|`wait()`|`sleep()`|
|---|---|
|Object class method|Thread class static method|
|Used for thread coordination|Used to pause execution|
|Releases the object's monitor|Doesn't release an owned monitor|
|Called on an object|Called using `Thread.sleep()`|
|Must own the monitor|Doesn't require synchronization|

Example:

```
synchronized (obj) {
    obj.wait();
}
```

Compare:

```
Thread.sleep(1000);
```

These are fundamental multithreading interview concepts.

####  `finalize()` **method**

This is a legacy method associated with garbage collection.

Historically, the JVM could invoke `finalize()` before reclaiming an object.

Example:

```
class Student {

    @Override
    protected void finalize() {
        System.out.println("Object is being finalized");
    }
}
```

You might have seen examples like:

```
Student s = new Student();

s = null;

System.gc();
```

People sometimes expect `finalize()` to execute immediately.

**That expectation is incorrect.**

- Garbage collection is not guaranteed to happen immediately.
    
- Calling `System.gc()` is only a request.
    
- Execution of `finalize()` is not guaranteed.
    
- It can cause unpredictable resource-management behavior.
    

Deprecated -`finalize()` has been deprecated since Java 9 and deprecated for removal since Java 18.

Don't use it in modern Java development.

For resource management, prefer:

- `try-with-resources`
    
- `AutoCloseable`
    
- Explicit resource closing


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


## Variable hiding

How that internals work if two classes have same variable names and they use inheritance ,how the usage of this and super works
### Example 1
```
package test;

class Vehicle {
    String name;

    Vehicle(String name) {
        this.name = name;
    }

    Vehicle() {
    }

    void display() {
        System.out.println(this.name);
    }
}

class Car extends Vehicle {
    String name;

    Car(String name) {
        this.name = name;
    }

    void display() {
        System.out.println(this.name);
        System.out.println(super.name);
        super.display();
    }
}

public class ex2 {
    public static void main(String args[]) {
        Vehicle v = new Vehicle("Porchse");
        Car c = new Car("911");

        c.display();
        v.display();
    }
}
```
#### Step 1

```
Vehicle v = new Vehicle("Porchse");
```

Calls:

```
Vehicle(String name)
```

Execution:

```
this.name = name;
```

So:

```
Vehicle object

Vehicle.name = "Porchse"
```

---

#### Step 2

```
Car c = new Car("911");
```

Your constructor is:

```
Car(String name)
{
    this.name = name;
}
```

Notice something important.

Since you **didn't write `super(...)`**, Java automatically inserts

```
super();
```

So internally it becomes:

```
Car(String name)
{
    super();      // inserted by Java
    this.name = name;
}
```

---

#### First

```
super();
```

calls

```
Vehicle()
```

Your default constructor does nothing.

So

```
Vehicle.name = null  (Car's object)
```

---

#### Then

```
this.name = name;
```

Which `name`?

Since you're inside **Car**,

```
this.name
```

means

```
Car.name
```

So now the object is

```
Car Object

---------------------
Vehicle.name = null
---------------------
Car.name = "911"
---------------------
```

---

#### Step 3

```
c.display();
```

Runs

```
Car.display()
```

#### First

```
System.out.println(this.name);
```

Inside Car,

```
this.name
```

means

```
Car.name
```

Output

```
911
```

---

#### Next

```
System.out.println(super.name);
```

`super`

means

```
Vehicle.name (car's object)
```

which is

```
null
```

Output

```
null
```

---

#### Next

```
super.display();
```

This executes

```
Vehicle.display()
```

Inside it

```
System.out.println(this.name);
```

Now here's the interesting part.

`this` is still the **Car object**.

But `Vehicle.display()` was compiled inside Vehicle.

So

```
this.name
```

is resolved to

```
Vehicle.name (Car's object)
```

NOT

```
Car.name
```

Vehicle.name is

```
null
```

Output

```
null
```

---

#### Finally

```
v.display();
```

Vehicle.name

contains

```
Porchse
```

Output

```
Porchse
```

---

### Final Output

```
911
null
null
Porchse
```

### Example 2
```
package test;

class Vehicle {
    String name;

    Vehicle(String name) {
        this.name = name;
    }

    Vehicle() {
    }

    void display() {
        System.out.println(this.name);
    }
}

class Car extends Vehicle {
    String name;

    Car(String name) {
        super(name);
    }

    void display() {
        System.out.println(this.name);
        System.out.println(super.name);
        super.display();
    }
}

public class ex2 {
    public static void main(String args[]) {
        Vehicle v = new Vehicle("Porchse");
        Car c = new Car("911");

        c.display();
        v.display();
    }
}
```

#### Output
```
null
911
911
porchse
```


#### conclusion
`this` always refers to the **current object**, which is the object that was created (even if it's a child object). When a child object is created, the parent constructor runs first. Inside the parent constructor, `this` still refers to the **same child object**, not a separate parent object. Therefore, if the parent constructor initializes an inherited field using `this`, it initializes the parent part of that child object.



### final conclusion
`this` always refers to the current object, which is the object that was created (even if it's a child object). When a child object is created, the parent constructor runs first. Inside the parent constructor, `this` still refers to the same child object, not a separate parent object. Therefore, if the parent constructor initializes a field using `this`, it initializes the parent field that exists inside that child object. When multiple classes in the inheritance hierarchy have fields with the same name, the executing class determines which field `this.field` refers to.

# Method overriding

Method overriding happens when a class provides its own implementation of a method which already exists in the parent class.
The key idea:

> **Same method → Parent has it → Child gives its own version.**

### Basic example

```
class Animal {
    void sound() {
        System.out.println("Animal makes sound");
    }
}

class Dog extends Animal {
    void sound() {
        System.out.println("Dog barks");
    }
}
```

Here, `Dog` **overrides** `sound()`.

Now:

```
Dog d = new Dog();
d.sound();
```

Output:

```
Dog barks
```

The child version is executed.
## Why do we need overriding?

Imagine:

```
class Animal {
    void sound() {
        System.out.println("Animal makes sound");
    }
}
```

Every animal has a different sound.

Instead of creating completely different method names:

```
dogSound()
catSound()
lionSound()
```

we keep the **same method name**:

```
sound()
```

and let each child provide its own implementation.

```
             Animal
              sound()
                ↑
       ┌────────┼────────┐
       ↓        ↓        ↓
      Dog      Cat      Lion
     sound()  sound()  sound()
     bark     meow     roar
```
## What if you want the parent's version?

That's where your previous `super` knowledge comes in.

```
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    void sound() {
        System.out.println("Dog bark");
        super.sound();
    }
}
```

Now:

```
Dog d = new Dog();
d.sound();
```

Output:

```
Dog bark
Animal sound
```

So:

```
sound();
```

inside `Dog` → calls the overridden child version.

```
super.sound();
```

→ explicitly calls the parent version.

## Table 1

| Rule                                  | Method Overriding                                            |
| ------------------------------------- | ------------------------------------------------------------ |
| **Inheritance required?**             | ✅ Yes                                                        |
| **Same method name?**                 | ✅ Yes                                                        |
| **Same parameter list?**              | ✅ Yes                                                        |
| **Return type**                       | Same, or **covariant return type**                           |
| **Access modifier**                   | Cannot be **more restrictive**                               |
| `public` → `protected`                | ❌ Not allowed                                                |
| `protected` → `public`                | ✅ Allowed                                                    |
| `default` → `protected`               | ✅ Allowed                                                    |
| `protected` → `default`               | ❌ Not allowed                                                |
| `private` method                      | ❌ Cannot be overridden                                       |
| `static` method                       | ❌ Cannot be overridden; **method hiding**                    |
| `final` method                        | ❌ Cannot be overridden                                       |
| Constructor                           | ❌ Cannot be overridden                                       |
| `abstract` method                     | ✅ Must be overridden by concrete subclass                    |
| `throws` clause                       | Cannot throw a **broader checked exception**                 |
| Can throw narrower checked exception? | ✅ Yes                                                        |
| Can throw unchecked exception?        | ✅ Yes                                                        |
| `@Override` annotation                | Not mandatory, but **strongly recommended**                  |
| Binding                               | Overridden instance methods use **runtime/dynamic dispatch** |
## Table 2

| `final/static`?       | Can it be overridden?                       |
| --------------------- | ------------------------------------------- |
| `final class`         | ❌ No inheritance → no overriding            |
| `final method`        | ❌ No                                        |
| `static method`       | ❌ No → hidden                               |
| `static nested class` | ❌ Not applicable; classes aren't overridden |
#  Polymorphism

## 1.Definition

The word literally means poly=many, morph=forms, so it means one thing can take many forms .
Polymorphism essentially means that the same method can behave differently according to the object that's involved

For example:
```
Animal a;

a=new Dog();
a.sound();     //Dog's sound

a=new cat();
a.sound();     //Cat's sound
```

The method call is same but the behavior changes according to the object that's created. Where a is referring to a dog or cat.
That's polymorphism.

## 2. Why Do We Need Polymorphism?

Imagine you have:

```
Dog
Cat
Lion
```

and each has:

```
sound()
```

Without polymorphism, you might need:

```
Dog d = new Dog();
Cat c = new Cat();
Lion l = new Lion();

d.sound();
c.sound();
l.sound();
```

That's fine for three animals.

But imagine you have **10,000 different animals**.

Polymorphism allows you to work with them through their common parent:

```
Animal a;
```

Then:

```
a = new Dog();
a.sound();

a = new Cat();
a.sound();

a = new Lion();
a.sound();
```

The code can treat them all as `Animal`, while Java chooses the appropriate implementation.
## 3. The Two Types of Polymorphism in Java

There are two major forms:

```
                    Polymorphism
                         |
              ┌──────────┴──────────┐
              ↓                     ↓
       Compile-time             Runtime
       Polymorphism             Polymorphism
              |                     |
         Overloading             Overriding
```


Compile-time polymorphism

Usually achieved through:

> **Method overloading**

 Runtime polymorphism

Achieved through:

> **Method overriding + inheritance**


## 4. Compile-Time Polymorphism

Consider:

```
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

Now:

```
Calculator c = new Calculator();

c.add(10, 20);
c.add(10, 20, 30);
```

Same method name:

```
add()
```

but different parameter lists.

Java determines which method to call **during compilation**.

Therefore:

> **Compile-time polymorphism**

This is also called:

> **Static polymorphism / early binding**

## 5. Runtime Polymorphism

Now the important one.

```
class Animal {

    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    void sound() {
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {

    void sound() {
        System.out.println("Cat meows");
    }
}

public class h {

    public static void main(String args[]) {

        Animal a;

        a = new Dog();
        a.sound();

        a = new Cat();
        a.sound();
    }
}
```

Output:

```
Dog barks
Cat meows
```

Notice something strange.

The variable is:

```
Animal a;
```

But the actual object is:

```
new Dog()
```

and later:

```
new Cat()
```

Java chooses the method based on the **actual object at runtime**.

That's runtime polymorphism.
### 5.1 But Which Overridden Method Executes?

Now:

```
class Animal {
    void sound() {
        System.out.println("Animal");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog");
    }
}
```

Then:

```
Animal a = new Dog();

a.sound();
```

The compiler sees:

```
Animal has sound()
```

So compilation succeeds.

But at runtime, JVM sees:

```
Actual object = Dog
```

So it executes:

```
Dog.sound()
```

Output:

```
Dog
```

This is the core mechanism of **runtime polymorphism**.


### 5.2 What Can the Reference Access?

Suppose:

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
Animal a = new Dog();
```

Can you do:

```
a.eat();
```

✅ Yes.

Because `eat()` belongs to `Animal`.

But:

```
a.bark();
```

❌ Compile-time error.

Why?

Because the **reference type** is `Animal`.

The compiler looks at:

```
Animal a
```

and says:

> "I only know that `a` is an Animal. I cannot assume that every Animal can bark."

This is extremely important.

#### Why Can't We Access `bark()`?

```
Animal a = new Dog();

a.bark();
```

Even though the object is actually a Dog, the compiler rejects it.

Why?

Because **method availability is checked using the reference type**.

The compiler doesn't execute the program to determine the actual object.

It only knows:

```
Animal a
```

So:

```
a.bark();
```

is invalid because `Animal` doesn't declare `bark()`.

### 5.3 The Most Important Concept: Reference Type vs Object Type

This is where you need to be extremely clear.

Look at:

```
Animal a = new Dog();
```

There are two types involved.

#### Reference type

```
Animal
```

This is the **type of the reference variable**.

#### Object type

```
Dog
```

This is the **actual object created**.

Think:

```
Animal a = new Dog();
       ↑          ↑
   reference    object
     type        type
```

This distinction is **fundamental** to polymorphism.

#### Note
Method overriding is the mechanism that provides run time polymorphism

#### Very basic example

```
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.sound();
    }
}
```

#### Output

```
Dog barks
```

#### Why is this runtime polymorphism?

Look at this:

```
Animal a = new Dog();
```

The **reference type** is `Animal`, but the **actual object** is `Dog`.

Then:

```
a.sound();
```

Java decides **at runtime** which `sound()` method to execute.

Since the actual object is `Dog`, it executes:

```
Dog's sound()
```

So:

> **One reference → different behavior depending on the actual object.**

That's **runtime polymorphism**.

#### Think of it like this

```
Animal a = new Dog();
         ↓
     reference
         ↓
       Dog object
         ↓
      a.sound()
         ↓
   Dog.sound() runs
```

And if we change:

```
Animal a = new Cat();
a.sound();
```

then `Cat.sound()` runs.

**Important:** Runtime polymorphism requires **inheritance + method overriding + parent reference pointing to child object**.

```
Method Overriding + Parent reference + Child object
       ↓
Method call
       ↓
Decision made at RUNTIME
       ↓
Runtime Polymorphism
```

#### Here a=new Animal();
```
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Animal();
        a.sound();
    }
}
```

Then **this is NOT runtime polymorphism**.

Why? Because both the **reference type** and the **actual object** are `Animal`.

```
Animal a = new Animal();
   ↑          ↑
reference   actual object
```

So when:

```
a.sound();
```

Java calls:

```
Animal.sound()
```

#### Compare the two

**1. Runtime polymorphism:**

```
Animal a = new Dog();
a.sound();
```

➡️ `Dog.sound()` runs ✅

**2. Normal method call:**

```
Animal a = new Animal();
a.sound();
```

➡️ `Animal.sound()` runs ❌ not runtime polymorphism

#### The key thing 🔥

The **overriding itself** is what makes runtime polymorphism possible, but you actually **demonstrate runtime polymorphism when a parent reference points to a child object**:

```
Animal a = new Dog();
```

That's the part you should remember.

#### How method overriding enables run time poly
##### 1. First, method overriding

Suppose:

```
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}
```

Here, `Dog` **overrides** `Animal`'s `sound()`.

So now there are **two versions** of `sound()`:

```
Animal → sound() → "Animal sound"
Dog    → sound() → "Dog barks"
```

##### 2. Now overriding enables runtime polymorphism

We create:

```
Animal a = new Dog();
```

This is the important part.

The reference says:

```
Animal
```

but the actual object is:

```
Dog
```

Now:

```
a.sound();
```

Which `sound()` should run?

Because `Dog` **overrode** `sound()`, Java can choose the `Dog` implementation based on the **actual object at runtime**.

```
Animal a = new Dog();
          ↓
     actual object
          ↓
         Dog
          ↓
      a.sound()
          ↓
   Dog.sound() runs
```

That's **runtime polymorphism**.

##### What if there was NO overriding?

Suppose:

```
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    // no sound() here
}
```

Then:

```
Animal a = new Dog();
a.sound();
```

There isn't a different `Dog.sound()` implementation to choose.

So it simply uses the inherited `Animal.sound()`.

#### So remember this relationship 🧠

**Method overriding creates different implementations.**

**Parent reference + child object allows Java to choose between those implementations at runtime.**

Therefore:

> **Method overriding is the foundation/mechanism that makes runtime polymorphism possible.**

And the classic runtime-polymorphism pattern is:

```
Parent ref = new Child();
ref.overriddenMethod();
```

For example:

```
Animal a = new Dog();
a.sound();       // Dog's version
```

```
Animal a = new Cat();
a.sound();       // Cat's version
```

**Same `a.sound()` call → different behavior depending on the object.**

That's literally **poly (many) + morph (forms)**. 💯


### 5.4 Dynamic method dispatch
#### a) Definition

**Dynamic Method Dispatch** is the mechanism by which Java decides **at runtime which overridden method to execute**.

It is the basis of **runtime polymorphism**.

#### b) Basic Example

```
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.sound();
    }
}
```

**Output:**

```
Dog barks
```

#### c) Why?

Look at:

```
Animal a = new Dog();
```

There are **two types** involved:

- **Reference type:** `Animal`
- **Object type:** `Dog`

At compile time:

```
a.sound();
```

Java checks whether `Animal` has a `sound()` method.

At runtime, Java looks at the **actual object**:

```
a → Dog object
```

Since `Dog` has overridden `sound()`, Java executes:

```
Dog.sound()
```

This runtime decision is **Dynamic Method Dispatch**.

#### NOTE: if Animal does not have sound()
Suppose:

```
class Animal {
}

class Dog extends Animal {
    void sound() {
        System.out.println("Dog barks");
    }
}

Animal a = new Dog();
a.sound();
```

Here Java first looks at the **reference type**:

```
a.sound();
```

It asks:

> **Does `Animal` have a `sound()` method?**

❌ **No.**

Therefore, this code **will not compile**.

#### Why?

Even though the actual object is a `Dog`, the reference is an `Animal` reference.

```
Animal a = new Dog();

Animal reference
      ↓
   Dog object
```

The reference can only access methods that are available through `Animal`.

So:

```
a.sound();   // ❌ Compile-time error
```

#### But this works:

```
Animal a = new Dog();
```

because creating the object is perfectly valid.

You just can't do:

```
a.sound();
```

through an `Animal` reference if `Animal` doesn't declare/inherit `sound()`.

#### Compare:

```
class Animal {
    void sound() {
        System.out.println("Animal");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog");
    }
}
```

```
Animal a = new Dog();
a.sound();
```

Java:

```
1. Compile time:
   Does Animal have sound()? → YES ✓

2. Runtime:
   What is the actual object? → Dog

3. Dog has overridden sound()
   → Execute Dog.sound()
```

**So the parent/reference type must have the method for the call to be legal. Then runtime dispatch decides which overridden version runs.** 🔥

#### d) The key rule 🔥

> **Reference type decides what methods are accessible.**  
> **Object type decides which overridden method actually runs.**

For:

```
Animal a = new Dog();
a.sound();
```


---

#### e) Dynamic Method Dispatch requires

Usually, you need:

1. **Inheritance**
2. **Method overriding**
3. **Parent-class reference**
4. **Child-class object**

#### f)For Dynamic Method Dispatch, the method must be **available in the reference type**, and the child may either **override it or inherit it**.

##### Case 1: Available in both → overriding

```
class Animal {
    void sound() {
        System.out.println("Animal");
    }
}

class Dog extends Animal {
    void sound() {
        System.out.println("Dog");
    }
}

Animal a = new Dog();
a.sound();  // Dog
```

Here `sound()` exists in both → **Dog's overridden method executes.**

##### Case 2: Only available in parent → inherited

```
class Animal {
    void sound() {
        System.out.println("Animal");
    }
}

class Dog extends Animal {
}

Animal a = new Dog();
a.sound();  // Animal
```

`Dog` doesn't have its own `sound()`, but it **inherits** `Animal.sound()` → it still executes.

##### Case 3: Only available in child → ❌

```
class Animal {
}

class Dog extends Animal {
    void bark() {
        System.out.println("Bark");
    }
}

Animal a = new Dog();
a.bark();   // ❌ Compile-time error
```

Because `bark()` isn't available through the `Animal` reference.

The rule to remember 🔥

> **The method must be available in the reference type. If the child overrides it, the child's version runs at runtime. If it doesn't override it, the inherited parent version runs.**

### 5.5 The Deep Rule

Remember this:

> **Reference type determines what you are allowed to call.**
> 
> **Object type determines which overridden implementation actually runs.**

### 5.6 Upcasting

#### a) Definition

**Upcasting** means converting a **child class reference into a parent class reference**.
```
Dog d = new Dog();

Animal a = d;
```

Here:

- `Dog` → child class
- `Animal` → parent class
- `a` → parent reference
- Actual object → `Dog`
#### b) Why is it called Upcasting?

Because we move **up the inheritance hierarchy**:
This is **upcasting**.

```
        Animal
          ↑
         Dog
```

  ```
  Dog d = new Dog();
  Animal a = d;   // Upcasting
  ```

#### c) Upcasting can be implicit

Java automatically performs upcasting.

`Dog d = new Dog();`
`Animal a = d;`

You don't need to do it explicitly:

`Animal a = (Animal) d;`

Although this is technically possible, the cast is unnecessary.

#### d) What can we access?

This is the **most important point**.

When you have:

Animal a = new Dog();

The **reference type** is `Animal`.

Therefore, you can directly access only members available through `Animal`.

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

```
Animal a = new Dog();
a.eat();   // ✅
a.bark();  // ❌
```

Even though the actual object is a `Dog`, the reference is `Animal`.

---

#### e) But overridden methods behave differently

This is where **runtime polymorphism** comes in.

```
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog sound");
    }
}
```

```
Animal a = new Dog();
a.sound();
```

Output:
Dog sound

Why?
Because:

Reference type → Animal
Actual object  → Dog

For an **overridden instance method**, Java chooses the implementation based on the **actual object at runtime**.

---

#### f) Upcasting + Runtime Polymorphism

This is the classic pattern:

```
Animal a = new Dog();
a.sound();
```

Think:
```
        Animal reference

              ↓

        ┌───────────┐

        │ Dog object│

        └───────────┘
```

The reference determines **what members you can access**.

The actual object determines **which overridden method executes**.

---

#### g) Why use Upcasting?

It allows us to treat different child objects uniformly.

```
Animal a1 = new Dog();
Animal a2 = new Cat();
Animal a3 = new Cow();
```

Now all three can be handled as `Animal`.

```
a1.sound();
a2.sound();
a3.sound();
```

Each object can provide its own implementation of `sound()`.

This is one of the foundations of **polymorphism**.

---

#### h) Important limitation

Suppose:

```Animal a = new Dog();```

You cannot directly do:

```a.bark();   // ❌```

because `bark()` belongs to `Dog`, not `Animal`.

To access it, you need **downcasting**:

```
Dog d = (Dog) a;
d.bark();
```

So the relationship is:
```
Dog d = new Dog();

Animal a = d;       // Upcasting

                     ↓

              Animal reference

  

Dog d2 = (Dog) a;   // Downcasting

                     ↓

                Dog reference
```
#### ⭐ Core rule to remember

> **Upcasting: Child object → Parent reference.**

Animal a = new Dog();

And:

> **Reference type decides what you can access; actual object decides which overridden method runs.**

That second rule is **extremely important for understanding runtime polymorphism**.

### 5.7 Downcasting

#### a. Definition

**Downcasting** means converting a **parent class reference into a child class reference**.

```
Animal a = new Dog();
Dog d = (Dog) a;
```

Here:

- `Animal` → parent class
- `Dog` → child class
- `a` → parent reference
- `d` → child reference
- Actual object → `Dog`

This is **downcasting**.

---

#### b. Why is it called Downcasting?

Because we move **down the inheritance hierarchy**:

```
        Animal

          ↑

         Dog
```

```
Animal a = new Dog();
Dog d = (Dog) a;   // Downcasting
```
`Animal` → `Dog` = moving downward.

---

#### c. Explicit casting is required

Unlike upcasting, downcasting is **not automatic**.

❌ This is not allowed:

```
Animal a = new Dog();
Dog d = a;
```
You must explicitly cast:

```
Dog d = (Dog) a;
```
---

#### d. Why do we need downcasting?

After upcasting:

`Animal a = new Dog();`

The reference type is `Animal`.

So you cannot access methods that exist only in `Dog`.

`a.bark();   // ❌
`
After downcasting:

```
Dog d = (Dog) a;
d.bark();   // ✅
```

So downcasting allows you to access **child-specific members**.

---

#### e. Downcasting works only when the actual object is the child

This is extremely important.
```
Animal a = new Dog();
Dog d = (Dog) a;   // ✅
```

Why?

Reference type → Animal
Actual object  → Dog

The object really is a `Dog`, so the cast is valid.

---

#### f. Invalid downcasting

```
Animal a = new Cat();
Dog d = (Dog) a;   // ❌
```

The reference is `Animal`, but the actual object is `Cat`.

```
Animal
 ├── Dog
 └── Cat
```

a → Cat object

You cannot turn a `Cat` object into a `Dog`.

This causes:
ClassCastException at runtime.


---

#### g. Using `instanceof` to prevent the error

You can check the actual object before downcasting:

```
Animal a = new Cat();

if (a instanceof Dog) {
    Dog d = (Dog) a;
    d.bark();
}
```
Since `a` actually refers to a `Cat`, the condition is false.

---

#### h. Upcasting → Downcasting

These two are opposites.

```
Dog d1 = new Dog();
Animal a = d1;       // Upcasting
Dog d2 = (Dog) a;    // Downcasting
```

Think:
```
Dog object

    ↓

Animal reference

    ↓

Dog reference
```
---

#### i. Down casting and polymorphism

Consider:
```
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}
```
  

```
class Dog extends Animal {
    void sound() {
        System.out.println("Dog sound");

    }

    void bark() {
        System.out.println("Barking");
    }
}
```

```
Animal a = new Dog();
a.sound();   // Dog sound
```
Even before down casting, the overridden method works because of **runtime polymorphism**.

Then:

```
Dog d = (Dog) a;
d.bark();    // Barking
```

Down casting is needed here because `bark()` is **specific to `Dog`**.

---

#### j. Key distinction

```
Upcasting->
Child reference → Parent reference
Usually implicit
Safer
Used heavily for polymorphism
```

  
```
Down casting->
Parent reference → Child reference
Explicit cast required
Can cause ClassCastException
Used to access child-specific members
```
#### ⭐ Core rule to remember

> **Downcasting = converting a parent reference back into a child reference.**
```
Animal a = new Dog();
Dog d = (Dog) a;
```

And the golden rule:

> **Downcasting is valid only if the actual object is an instance of the target child class.**


### 5.8 The Real Power: Methods Taking Parent Types
```
class Animal {

    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {

    @Override
    void sound() {
        System.out.println("Cat meows");
    }
}

class Lion extends Animal {

    @Override
    void sound() {
        System.out.println("Lion roars");
    }
}

public class Main {

    static void makeSound(Animal a) {
        a.sound();
    }

    public static void main(String[] args) {

        makeSound(new Dog());
        makeSound(new Cat());
        makeSound(new Lion());
    }
}
```

#### But why is this actually powerful?

Without polymorphism, you might write:

```
static void makeDogSound(Dog d) {

    d.sound();
}
```
  

```
static void makeCatSound(Cat c) {

    c.sound();

}
```


```
static void makeLionSound(Lion l) {

    l.sound();
    
}
```



That's ugly.

```
And imagine you have:

Dog

Cat

Lion

Tiger

Elephant

Horse

Cow

Monkey

```

You'd need a separate method for every animal.

Instead, you write **one method**:

```
static void makeSound(Animal a) {
    a.sound();
}
```

And every future subclass automatically works:

```
makeSound(new Dog());

makeSound(new Cat());

makeSound(new Lion());

makeSound(new Tiger());

makeSound(new Horse());
```
You don't have to modify `makeSound()`.


### 5.9 A REAL LIFE EXAMPLE

```
class Payment {

    void pay() {
        System.out.println("Making a payment");
    }
}

class CreditCard extends Payment {

    @Override
    void pay() {
        System.out.println("Payment made using Credit Card");
    }
}

class UPI extends Payment {

    @Override
    void pay() {
        System.out.println("Payment made using UPI");
    }
}

public class Main {

    static void processPayment(Payment p) {
        p.pay();
    }

    public static void main(String[] args) {

        processPayment(new CreditCard());
        processPayment(new UPI());
    }
}
```

 #### Output
```
Payment made using Credit Card
Payment made using UPI**
```

### 5.10 Accessing variables

This is an important trap.

Methods and variables behave differently.

```
class Animal {
    String name = "Animal";
}
class Dog extends Animal {
    String name = "Dog";
}
```

Now:

```
Animal a = new Dog()
System.out.println(a.name);
```
What happens?

Output:

```
Animal
```

Not:
```
Dog
```

Why?

Because **instance variables are not dynamically dispatched**.

Variables are resolved based on the **reference type**.

```
a.name

 ↓

reference type = Animal

 ↓

Animal.name
```

But methods:

```
a.sound()
```

are dynamically dispatched when overridden:

```
actual object = Dog

 ↓

Dog.sound()
```

#### Remember:

> **Methods → runtime dispatch**
> 
> **Fields → reference-type resolution**

This is a classic interview trap.

### 5.11  What About Static Methods?

Another important trap.

Static methods are **not overridden** in the runtime-polymorphism sense.

They are **hidden**.

Example:

```
class Animal {

    static void show() {

        System.out.println("Animal");

    }

}

class Dog extends Animal {

    static void show() {

        System.out.println("Dog");

    }

}
```

Now:

```
Animal a = new Dog();
a.show();
```

Output:

Animal

Why?

Because static methods belong to the **class**, not the object.

The reference type determines which static method is called.

So:

```
Overridden instance method

→ runtime polymorphism


Static method

→ no runtime polymorphism
```

Static methods are hidden, not overridden. They belong to the class, not the object, so the reference type (Animal) determines which static method is called — there's no runtime polymorphism for static methods.

### 5.12  Private and Final Methods in Polymorphism

#### a. Private Methods

A `private` method **cannot be overridden**.

##### Why?

Because a `private` method is **not inherited** by the child class.

> A method that is not inherited cannot be overridden.

Example
This causes a **compile-time error**.
```
class Animal {

    private void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    void sound() {
        System.out.println("Dog sound");
    }
}
```
Here, `Dog.sound()` is **not overriding** `Animal.sound()`.

They are two completely separate methods.
```
Animal
  |
  | private sound()
  |
  X  ← Not inherited
  |
Dog
  |
  | sound()
  ↓
Separate method
```

Therefore:

- `private` methods are **not inherited**
- `private` methods **cannot be overridden**
- They do **not participate in runtime polymorphism**

##### Important Example
```
class Animal {

    private void sound() {
        System.out.println("Animal sound");
    }

    void makeSound() {
        sound();
    }
}

class Dog extends Animal {

    void sound() {
        System.out.println("Dog sound");
    }
}
```

```
Animal a = new Dog();
a.makeSound();
```

Output:

```
Animal sound
```

Why?

`makeSound()` belongs to `Animal`, and its call:

```
sound();
```

refers to the `private` method inside `Animal`.

`Dog.sound()` is a separate method and does not override it.

##### Note
A `private` method is **not inherited** and cannot be accessed through the parent reference `a`.

So:
```
class Animal {

    private void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    void sound() {
        System.out.println("Dog sound");
    }
}

```

```
Animal a = new Dog();
a.sound();   // ❌ Compile-time error
```
The important point is:

> `a.sound()` looks for an accessible `sound()` method based on the **reference type `Animal`**. But `Animal.sound()` is private, so it cannot be accessed.

And the `Dog.sound()` method **does not override** `Animal.sound()` — it is a completely separate method.

#### b. Final methods

A `final` method **cannot be overridden**.

##### Why?

Because Java explicitly prevents a child class from providing a new implementation of a `final` method.
```
class Animal {

    final void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    void sound() {
        System.out.println("Dog sound");
    }
}

public class Main {

    public static void main(String[] args) {

        Animal a = new Dog();
        a.sound();
    }
}
```

This causes a **compile-time error**.

The parent is essentially saying:

> "This method's implementation cannot be changed by subclasses."

 Important Difference

Unlike `private`, a `final` method **is inherited**.
```
Animal
  |
  | final sound()
  ↓
Dog inherits sound()
  |
  X  ← Cannot override
```
Therefore:

- `final` methods **are inherited**
- `final` methods **cannot be overridden**
- They do **not participate in runtime polymorphism**

#### c) The Four Most Important Cases

Memorize the behavior, not the code.

|Member|Overridden?|Runtime polymorphism?|
|---|---|---|
|Instance method|✅ Yes|✅ Yes|
|Static method|❌ No|❌ No|
|Instance variable|❌ No|❌ No|
|Constructor|❌ No|❌ No|

So if you see:

Parent p = new Child();

ask:

> **What am I accessing?**

##### Method?

Potentially **Child's overridden version**.

##### Variable?

**Parent's version** based on reference type.

##### Static method?

**Parent's version** based on reference/class context.

##### Constructor?

Constructors aren't polymorphic.

### 5.13 Constructor + Polymorphism Trap

```
class Animal {
    Animal() {
        sound();
    }

    void sound() {
        System.out.println("Animal");
    }
}

class Dog extends Animal {
    Dog() {
        System.out.println("Dog constructor");
    }
    
    void sound() {
        System.out.println("Dog");
    }
}
```

```
Dog d = new Dog();
```

What happens?

The parent constructor runs first.

Inside the parent constructor:
```
sound();
```

Which method is called?

**Dog's `sound()`**.

Why?

Because `sound()` is an overridable instance method, and the actual object being constructed is a `Dog`.

This is a **dangerous design pattern**, because the child part of the object hasn't finished initialization yet.

So generally:

> **Avoid calling overridable methods from constructors.**

This is an important deeper Java concept.

The output is same even if you create
```
Animal a = new Dog();
```

### 5.14 Conclusion
Whenever you see:
```
Parent p = new Child();
```
split it mentally:
```
              Parent p = new Child()
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
   Reference Type         Object Type
      Parent                Child
          │                   │
          ↓                   ↓
What can I call?       Which overridden
                       method executes?
```

Then ask:

#### Step 1 — Compiler

> Is the method/member available through `Parent`?

If **no** → compile-time error.

If **yes** → continue.

#### Step 2 — Runtime

> Is this an overridden instance method?

If **yes** → JVM uses the actual object's implementation.

If **no** → normal compile-time/reference-based resolution applies.

#### ⭐ Core rule to remember
In Java runtime polymorphism, the reference type determines what members can be accessed, while the actual object determines which overridden instance method executes.

| Member                                        | Resolved based on               |
| --------------------------------------------- | ------------------------------- |
| **Instance variables/fields**                 | Reference type                  |
| **Static variables**                          | Reference type                  |
| **Static methods**                            | Reference type                  |
| **Which methods can be called**               | Reference type                  |
| **Overridden instance method implementation** | Actual object type              |
| **Overloaded method selection**               | Reference/compile-time types    |
| **Constructors**                              | Actual class being instantiated |
### ⭐The golden rule:

> **Compile time → reference type**  
> **Runtime → actual object type**

But remember that **static methods and fields don't participate in runtime polymorphism**.


## 6. Modifying the access

### Parent → Child

#### `public`

```
class Animal {
    public void sound() {}
}

class Dog extends Animal {
    public void sound() {}   // ✅
}
```

---

#### `protected → protected`

```
class Animal {
    protected void sound() {}
}

class Dog extends Animal {
    protected void sound() {}   // ✅
}
```

#### `protected → public`

```
class Animal {
    protected void sound() {}
}

class Dog extends Animal {
    public void sound() {}     // ✅
}
```

---

#### `default → default`

```
class Animal {
    void sound() {}
}

class Dog extends Animal {
    void sound() {}            // ✅
}
```

#### `default → protected`

```
class Animal {
    void sound() {}
}

class Dog extends Animal {
    protected void sound() {}  // ✅
}
```

#### `default → public`

```
class Animal {
    void sound() {}
}

class Dog extends Animal {
    public void sound() {}     // ✅
}
```

### So memorize only this:

```
Parent       Child

public    → public       ✅

protected → protected    ✅
protected → public       ✅

default   → default      ✅
default   → protected    ✅
default   → public       ✅
```

**Rule:** same access level or **increase** visibility.

And for **interfaces**, a normal abstract/default interface method is `public`, so the only overriding implementation that works is:

```
interface Animal {
    void sound();
}

class Dog implements Animal {
    public void sound() {}     // ✅
}
```


# Final Keyword

The basic idea is:

> **`final` means "this cannot be changed further."**

But _what_ cannot be changed depends on where you use it.

There are 3 major uses:
```
final
 ├── final variable
 ├── final method
 └── final class
```

## `final` Variable

A `final` variable **cannot be reassigned after it gets a value**.

```
final int x = 10;

x = 20;   // ❌ ERROR
```

Once `x` becomes `10`, you cannot make it `20`.

### Why use it?

When you want a value to remain constant.
```
final double PI = 3.14159;
```

## `final` Reference Variable

```
final Student s = new Student();
```
Can you do:
```
s = new Student();  // ❌
```
No.

But can you modify the object?
```
s.name = "Santosh";  // ✅
```

Yes!

Why?

Because `final` prevents the **reference from changing**, not necessarily the object.

Think:
```
s
│
│ final reference
▼
┌───────────────┐
│ Student       │
│ name = null   │
└───────────────┘
```
You cannot make `s` point somewhere else:
```
s ─────X────> another Student
```
But you can modify the existing object's fields.

Therefore:

> **`final` reference ≠ immutable object**

This is a VERY important interview concept.

### Without `final`

```
Student d = new Student();
d = new Student();  // ✅ Allowed
```

`d` is a **reference variable**, and you can make it refer to another `Student` object.
## `final` Method

Now we're getting into **inheritance**.

A `final` method **cannot be overridden by a child class**.
```
class Animal {

    final void sound() {
        System.out.println("Animal sound");
    }
}
```
Now:
```
class Dog extends Animal {

    void sound() {       // ❌ ERROR
        System.out.println("Dog sound");
    }
}
```

Why?

Because the parent said:
```
final void sound()
```
Meaning:

> "Child classes are not allowed to change my implementation."

### Why would we use a final method?

Suppose a parent class has some critical behavior that must remain unchanged.

```
class Bank {

    final void calculateInterest() {
        // important logic
    }
}
```
You don't want subclasses to override that logic.

## `final` Class

This is the third major use.

A `final` class **cannot be inherited**.
```
final class Animal {
}
```

```
class Dog extends Animal {   // ❌ ERROR
}
```
Because `Animal` is final.

It's basically saying:

> "This class is the end of the inheritance chain.

## Now Connect All Three

This is the easiest way to remember:

### `final` variable

final int x = 10;

➡️ **Cannot change the variable's value/reference.**

### `final` method

final void sound () {}

➡️ **Cannot override the method.**

### `final` class

final class Animal {}

➡️ **Cannot extend the class.**

`final` + Inheritance
```
                    final
                      │
          ┌───────────┼───────────┐
          ↓           ↓           ↓
       variable      method      class
          │           │           │
      cannot       cannot       cannot
      reassign     override     inherit
```


## One Important Trap: Constructors

Can a constructor be `final`?
```
final Animal() {
}
```

❌ **No.**

Constructors cannot be `final`.

Why?

Because constructors are **not inherited or overridden** in the first place.

`final` on a constructor would therefore make no sense.

## One More Important Trap: `final` + `static`

You will frequently see:

```
static final int MAX = 100;
```

This means:

- `static` → one copy belongs to the class
- `final` → cannot be reassigned

So:

class Config {

```
    static final int MAX_USERS = 100;
```
}

Access it as:

```
Config.MAX_USERS
```

These are commonly called **constants**.

By convention:

```
static final int MAX_USERS = 100;
```

uses uppercase letters with underscores.

## `final` vs `finally` vs `finalize`

Don't confuse these.

|Keyword|Meaning|
|---|---|
|`final`|Prevents change/inheritance/overriding|
|`finally`|Block used with exception handling|
|`finalize()`|Old GC-related method; deprecated and should not be used|

They're completely different concepts.

## General Note

->A method name can be the same as its class name

->method overloading works wit the final keyword
```
package build;

class Animal {

    final int aa(int num) {
        return num;
    }

    final int aa(int y, int x) {
        return x + y;
    }
}

public class finalll {

    public static void main(String args[]) {

        Animal a = new Animal();

        System.out.println(a.aa(10));
        System.out.println(a.aa(10, 11));
    }
}
```

# Wrapper Class

## Why do wrapper classes exist

Java has 8 primitive types
```
byte
short
int
long
float
double
char
boolean
```
these are not objects they are primitive types.

For example 
```
int x = 10;
```
`x `directly holds a primitive `int` value.

But java also has many APIs that work with objects ,not primitives.

The biggest example is the Collections Framework:

```
ArrayList<Integer> list=new ArrayList<>();
```
But you cannot do
```
ArrayList<int> list=new ArrayList<>();
```
why?
Because the <> in generics expects a reference type, not a primitive type.
so java provides wrapper classes

## What are wrapper classes

A wrapper class is a class that represents a primitive value as an object.
The mapping is

|Primitive|Wrapper|
|---|---|
|`byte`|`Byte`|
|`short`|`Short`|
|`int`|`Integer`|
|`long`|`Long`|
|`float`|`Float`|
|`double`|`Double`|
|`char`|`Character`|
|`boolean`|`Boolean`|
## Primitive vs Wrapper

```
int x=10;
```
here x is a variable whose type is primitive 

```
Integer x=10;
```
here x is a reference variable whose type is Integer.

## Box
### Boxing
Boxing means converting a primitive value into its corresponding wrapper object.

```
int x= 10;
Integer y=new Integer(x);
```

### Auto boxing
Java can perform boxing automatically

Instead of:
```
int x = 10;
Integer y = Integer.valueOf(x);
```
you can simply write
```
int x=10;
Integer y=x;
```

### Why is it called boxing
Imagine putting a value inside a box.
```
 Primitive:
  10

 ↓ boxing

┌──────────────┐
│ Integer      │
│     10       │
└──────────────┘
```
The wrapper object is essentially the "box" around the primitive value.

## Unbox
### Manual/Explicit Unboxing
Unboxing means converting a wrapper object into a primitive.

```
Integer x = 10;

int y = x.intValue();
```
### Automatic Unboxing
```
Integer x = 10;
int y = x;
```

##  Autoboxing in Collections
This is where you'll see it constantly.
```
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);
```

`add()` expects:
```
Integer
```

But you're giving:
```
int
```

Java automatically boxes them:

```
10
 ↓
Integer.valueOf(10)
```

So this:

```
list.add(10);
```

is conceptually similar to:

```
list.add(Integer.valueOf(10));
```
## Unboxing from Collections
```
ArrayList<Integer> list = new ArrayList<>();

list.add(10);

int x = list.get(0);
```

`list.get(0)` returns:
```
Integer
```
But `x` requires:
```
int
```
So Java automatically unboxes:
```
Integer
 ↓
int
```
Conceptually:
```
int x = list.get(0).intValue();
```

## Wrapper Classes are Immutable

This is important.

Suppose:

```
Integer x = 10;
```

You can't modify the existing `Integer` object from 10 to 20.

When you do:

```
x = 20;
```

you're effectively making `x` refer to another `Integer` value/object.

This is similar to `String` being immutable.

##  Very Important: `==` with Wrappers

This is where wrapper classes become tricky.

Consider:

```
Integer a = 100;
Integer b = 100;
System.out.println(a == b);
```

You might expect:
```
false
```
because they're objects.

But the result is typically:

```
true
```
Why?

```
Java caches certain `Integer` values, commonly **-128 through 127**.
```

So:
```
Integer a = 100;

Integer b = 100;
```

can refer to the same cached object.

Conceptually:

```
       ┌─────────────┐
a ────►│ Integer 100 │◄──── b
       └─────────────┘
```

Therefore:

```
a == b
```

can be `true`.

---
 But Look at This
```
Integer a = 200
Integer b = 200;
System.out.println(a == b);
```

This can produce:

```
false
```

because those values aren't guaranteed to come from the same cached object.

Therefore:

> **Never use `==` to compare wrapper values when you mean value equality.**

Use:

```
a.equals(b)
```

instead.

## Java  wrapped classes guaranteed cached range
range where both refer to same object
```
Byte       → -128 to 127
Short      → -128 to 127
Integer    → -128 to 127
Long       → -128 to 127

Character  → 0 to 127
Boolean    → true / false

Float      → no standard cache
Double     → no standard cache
```

## Wrapper class and null

You can do:
```
Integer x = null;
```
But you cannot do:
```
int x = null;   // ❌
```
Now:
```
Integer x = null;
int y = x;
```
What happens?

Java tries to unbox `x`.

But `x` is `null`.

So you get:

```
NullPointerException
```
Conceptually:
```
int y = x.intValue();
```

But you can't call a method on `null`.

So:

> **Auto unboxing a null wrapper causes `NullPointerException`.**

This is a very common interview question.
### Note

```
int x = 0;
```

A primitive has a value.

But:

```
Integer x = null;
```

A wrapper reference can represent **absence of a value**.

This is one reason wrapper types are useful when working with databases and frameworks.

## `parseInt()` vs `valueOf()`

`Very important distinction.

```
Integer.parseInt("123");
```

returns:

```
int
```

while:

```
Integer.valueOf("123");
```

returns:
```
Integer
```

`So:

```
int a = Integer.parseInt("123");
Integer b = Integer.valueOf("123");
```

## Why Do Generics Need Wrappers?
Because generics work with **reference types**, not primitive types.

# Abstract Keyword 

## Abstract means
The word abstract essentially means Incomplete/hiding implementation details and leaving 
certain behavior to subclasses.

In java , abstract can be used with classes and methods.

```
abstract class Animal{

abstract void sound();

}
```

Here ``Animal ``is an abstract class and ``sound ``is an abstract method.

## Why do we need abstraction 
 Suppose we have:
```
class Dog extends Animal {
    void sound() {
        System.out.println("Bark");
    }
}

class Cat extends Animal{
    void sound() {
        System.out.println("Meow");
    }
}
```

 
 Every animal has some kind of sound but the `Animal` class doesn't know exactly what sound every animal should make.
 So we can say
 ```
 abstarct class Animal
 {
 abstract void sound();
 }
 ```
The parent says 
"Every Animal must have a sound ,but i won't decide what it is"
 That's abstraction.
## Abstract Method
Abstract method has no implementation or body.
```
abstract void sound();
```
Notice:
```
void sound() {
    // implementation
}
```
is different from
```
abstract void sound();
```
An abstract method ends with `;`

Rules
An abstraction method 
- has `abstract`
- has no body
- must be implemented by a concrete subclass

## Abstract class
 A class containing abstract method must itself be abstract.
```
abstract class Animal
{
abstract void sound();
}
```
You cannot do:
```
Animal a=new Animal();
```
Why because Animal is incomplete.
It says:
```
Animal
  ↓
sound() → ????
```
There's no implementation of sound().

### Note
Abstract classes can have normal methods
 An abstract class does not mean every class must be abstract.
 You can have
 ```
 abstract class Animal {

    abstract void sound();

    void eat() {
        System.out.println("Animal eats");
    }
}
 ```
### Abstract classes contain
 - Abstract methods
 - Concrete methods
 - Variables
 - Constructors
 - Static methods
 - Final methods
 - Instance methods
 - Static variables
 - Initializers blocks

## Example
```
abstract class Animal {

    String name;

    Animal(String name) {
        this.name = name;
    }

    abstract void sound();

    void eat() {
        System.out.println(name + " is eating");
    }
}
```
child:
```
class Dog extends Animal {

    Dog(String name) {
        super(name);
    }

    @Override
    void sound() {
        System.out.println("Bark");
    }
}
```
Then
```
Dog d = new Dog("Bruno");

d.sound();
d.eat();
```
output
```
Bark
Bruno is eating
```

## Constructors in abstract classes
If i can't create a object or class then why does it need a constructor
Because the abstract class portion of a child object still needs to be initialized.
Consider:
```
abstract class Animal {

    Animal() {
        System.out.println("Animal constructor");
    }
}

class Dog extends Animal {

    Dog() {
        System.out.println("Dog constructor");
    }
}
```

```
Dog d = new Dog();
```

```
Animal constructor
Dog constructor
```
The Dog object contains the inherited/parent portion associated with `Animal` and the super class constructor initializes that part.

## Abstract Class Reference
```
abstract class Animal {

    abstract void sound();

}

class Dog extends Animal {

    void sound() {
        System.out.println("Barks");
    }
}

public class code1 {

    public static void main(String args[]) {

        Animal a = new Dog();

    }
}
```


You cannot
```
Animal a = new Animal();  // ❌
```
But you can
```
Animal a = new Dog();     // ✅
```
This is Upcasting.

Now:

```
a.sound();
```

calls:

```
Dog.sound()
```

because of **runtime polymorphism**.

So abstraction and polymorphism often work together.

## Abstract method must be implemented
```
abstract class Animal {

    abstract void sound();
}
```

Then:
```
class Dog extends Animal {

}
```

This gives an error.

Why?

`Dog` hasn't implemented:

```
sound()
```

There are only two choices:

### Option 1: Implement it
```
class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Bark");
    }
}
```

### Option 2:Make Dog abstract
```
abstract class Dog extends Animal {
}
```
now Dog doesn't have to implement sound() yet.

the next subclass which inherits Animal Or Dog should implement the sound method

> A concrete subclass must implement all inherited abstracted methods.

## Multilevel Abstract Inheritance
You can have
```
abstract class Animal {
    abstract void sound();
}
```

```
abstract class Mammal extends Animal {
}
```

```
class Dog extends Mammal {

    @Override
    void sound() {
        System.out.println("Bark");
    }
}
```
So here the responsibility can be passes down the inheritance chain.

## Abstract methods can have final and static methods
```
abstract class Animal {

    abstract void sound();

    final void breathe() {
        System.out.println("Breathing");
        
        static void eat()
        {
        System.out.println("Animal eating");
        }
    }
}
```
breathe () cannot be overridden.

```
abstract method
→ must be implemented

final method
→ cannot be overridden
```
Completely different concepts.

## Can a abstract method be?

### Final

No.
```
abstract final void sound();  // ❌
```
Because:

- `abstract` says: **"Subclass MUST override this."**
- `final` says: **"Subclass CANNOT override this."**

They contradict each other.

### Static

No.
```
abstract static void sound();  // ❌
```
Why?

An abstract method requires subclass implementation/overriding.

But static methods belong to the **class**, and static methods are **hidden**, not overridden
So:

```
abstract → requires overriding
static   → doesn't participate in overriding
```

Conflict.

### Private

No.
```
 private abstract void sound();  // ❌
```
why?
A private method isn't accessible to subclasses and therefore cannot be overridden.

But an abstract method needs to be implemented by a subclass.


### Public,protected,default
Yes.
```
public abstract void sound();
protected abstract void sound();
abstract void sound();    // package-private
```


## Can a abstract class be?

### Access modifiers
An abstract class **can be**:

```
public abstract class Animal
```

✅ `public`

```
abstract class Animal
```

✅ default/package-private

But:

```
private abstract class Animal
```

❌ **Top-level class cannot be `private`**

```
protected abstract class Animal
```

❌ **Top-level class cannot be `protected`**

However, if the abstract class is an **inner/nested class**, `private` and `protected` are allowed.

---

####  `static`

A **top-level abstract class cannot be `static`**:

```
static abstract class Animal
```

❌

But a **nested abstract class can be static**:

```
class Outer {
    static abstract class Animal {
    }
}
```

✅

---

####  `final`

```
abstract final class Animal
```

❌

Because:

- `abstract` → class **must be inherited**
- `final` → class **cannot be inherited**

They contradict each other.


## Abstract class can have no abstract methods

 This is perfectly legal

```
abstract class Animal {

    void eat() {
        System.out.println("Eating");
    }
}
```

There is no abstract method.

Why make it abstract then?

You might want to **prevent direct instantiation** while still providing common functionality for subclasses.

```
Animal a = new Animal(); // ❌
```
but:
```
class Dog extends Animal {
}

Dog d = new Dog();       // ✅
```

## Abstract class vs Normal class
| Feature          | Normal Class | Abstract Class |
| ---------------- | ------------ | -------------- |
| Object creation  | ✅            | ❌              |
| Abstract methods | ❌            | ✅              |
| Concrete methods | ✅            | ✅              |
| Constructor      | ✅            | ✅              |
| Variables        | ✅            | ✅              |
| Static methods   | ✅            | ✅              |
| Final methods    | ✅            | ✅              |
| Can be inherited | ✅            | ✅              |

## When to use abstract class

Use an abstract class when subclasses share:

### Common state

```
String name;
int age;
```

### Common behavior

```
void eat() { }
```

### But some behavior differs

```
abstract void sound();
```

For example:

```
                 Animal
              /          \
           Dog            Cat
            |              |
          Bark            Meow
```

Common:

```
name
eat()
sleep()
```

Different:

```
sound()
```

That's a perfect use case for an abstract class.

## Real World example
Imagine a payment system:

```
abstract class Payment {

    abstract void pay(double amount);

    void receipt() {
        System.out.println("Receipt generated");
    }
}
```

Different payment types:

```
class CreditCardPayment extends Payment {

    @Override
    void pay(double amount) {
        System.out.println("Paid using credit card");
    }
}
```

```
class UPIPayment extends Payment {

    @Override
    void pay(double amount) {
        System.out.println("Paid using UPI");
    }
}
```

Now:

```
Payment p = new UPIPayment();

p.pay(500);
p.receipt();
```

The parent defines the **contract**, while the child defines the **specific implementation**.

## Abstract + Polymorphism

```
abstract class Animal {

    abstract void sound();
}
```

```
class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Bark");
    }
}
```

```
class Cat extends Animal {

    @Override
    void sound() {
        System.out.println("Meow");
    }
}
```

Then:

```
Animal a;

a = new Dog();
a.sound();       // Bark

a = new Cat();
a.sound();       // Meow
```

The reference is:

```
Animal
```

but the actual object changes:

```
Dog
Cat
```

That's **runtime polymorphism using an abstract superclass**.

## Interview  questions

### What is an abstract class in Java?
An abstract class is a class declared with the `abstract` keyword that cannot be instantiated directly. It can contain both abstract methods, which have no implementation and must be implemented by concrete subclasses, and concrete methods containing shared behavior. It is commonly used when multiple subclasses share common state or behavior but need different implementations for certain operations.

### Why do we need abstract classes?
They allow us to define a common base with shared implementation while forcing subclasses to provide implementations for behavior that the parent cannot meaningfully define.


### Can we create an object of an abstract class?

❌ No.

```
Animal a = new Animal(); // ERROR
```

### Can an abstract class have a constructor?

✅ Yes.

### Can an abstract class have concrete methods?

✅ Yes.

### Can an abstract class have zero abstract methods?

✅ Yes.

### Can an abstract class have static methods?

✅ Yes.

### Can an abstract class have final methods?

✅ Yes.

### Can an abstract method be final?

❌ No.

### Can an abstract method be static?

❌ No.

### Can an abstract method be private?

❌ No.

### Can an abstract class be final?

❌ No.

### Can a concrete class extend an abstract class?

✅ Yes, but it must implement all inherited abstract methods.

## Core model

```
                    ABSTRACT CLASS
                          │
              ┌───────────┴───────────┐
              │                       │
        Common stuff             Incomplete stuff
              │                       │
        variables                 abstract methods
        constructors                    │
        normal methods                  │
              │                         │
              └──────────┬──────────────┘
                         ↓
                  Child implements
                  missing behavior
```

The **abstract class provides what is common**.

The **subclass provides what is specific**.

## Note
If a class extends an abstract class which has an abstract method then it must and should implement the abstract method.
# Inner class

An inner class is a class defined inside another class.
```
class Outer {

    class Inner {

    }
}
```
An inner class is used when a class is closely related to another class and doesn't need to exist independently.

## Why
why would you put a class inside another class?
 Imagine a Car class.
 A car has an Engine.
 ```
 class Car {

    class Engine {

    }
}
 ```
 An  Engine in this particular design is strongly associated with a Car.

  You could create:
  ```
  Car c=new Car();
  Car.Engine e=c.new Engine();
  ```

## Basic Example
```
 class Outer {

    int x = 10;

    class Inner {

        void display() {
            System.out.println(x);
        }
    }
}
```
Now:
```
public class Main {

    public static void main(String[] args) {

        Outer outer = new Outer();

        Outer.Inner inner = outer.new Inner();

        inner.display();
    }
}
```
Output:
```
10
```
Notice the slightly unusual Syntax:

```
Outer.Inner inner = outer.new Inner();
```
Why?
Because a normal inner class is associated with an instance of the outer class.

## Inner class  has access to outer class

Look at:
```
class Outer {

    private int x = 100;

    class Inner {

        void show() {
            System.out.println(x);
        }
    }
}
```
Even though x is:
```
private
```
the inner class can access it.
```
Outer o = new Outer();
Outer.Inner i = o.new Inner();

i.show();
```
Output:
```
100
```

So:

> An inner class can access the members of its enclosing outer class, including private members.

It can access private members because the inner class is considered a part of the outer class's implementation.

Think of:
```
Outer
│
├── private x
│
└── Inner
      │
      └── can access x
```
They are closely connected ,same for the inner class as well if it has a private variable the outer class can access it.

> You cannot access a non-static method or non-static variable inside a non-static inner class without creating an **Inner class object**. Creating only the Outer class object is not enough. You first create the Outer object, then use it to create the Inner object, and finally access the Inner class's members through that Inner object.
## Type of nested class

Java has several forms of classes declared inside another class.

```
Nested Classes
│
├── Static Nested Class
│
└── Inner Classes
     │
     ├── Member Inner Class
     ├── Local Inner Class
     └── Anonymous Inner Class
```

Technically , "Inner class" specifically refers to non static nested classes.

so 
```
static class Inner
```
is a static nested class , not technically an inner class.
### Static Nested Class

```
class Outer {

    static class Inner {

        void display() {
            System.out.println("Hello");
        }
    }
}
```
This is a **static nested class**.

You don't need an `Outer` object.

You can directly do:
```
Outer.Inner i=new Outer.Inner();
i.display();
```


#### Static Nested class and Outer Instance Variables
 
A static nested class doesn't automatically have an outer object reference.

Therefore:
```
class Outer {

    int x = 10;

    static class Inner {

        void display() {
            System.out.println(x); // ❌
        }
    }
}
```
This doesn't work because x  is non static and a static nested class cannot directly 
access a non-static member.

Instead you can do this
```
class Outer {
    int x = 10;

    static class Inner {
        void display(Outer obj) {
            System.out.println(obj.x);
        }
    }

    public static void main(String[] args) {
        Outer outer = new Outer();

        Outer.Inner i = new Outer.Inner();

        i.display(outer);
    }
}
```

#### Static Nested class and Outer Static Variables
This works
```
class Outer {

    static int x = 10;

    static class Inner {

        void display() {
            System.out.println(x); // ✅
        }
    }
}
```



### Member Inner Class
 This is a normal inner class
 
 ```
 class Outer {

    class Inner {

        void display() {
            System.out.println("Hello");
        }
    }
}
 ```
The `Inner` class is a member of `Outer`

To create it
```
Outer outer = new Outer();

Outer.Inner inner = outer.new Inner();
```

#### have to create an outer object

Because a normal inner class has an connection to an instance of outer class.

### Local Inner Class
A local inner class is a non-static nested class declared inside a method, constructor, or block. Its scope is limited to that method, constructor, or block.
```
class Outer {

    void display() {

        class Inner {
            void show() {
                System.out.println("Hello");
            }
        }

        // Inner class object
        Inner i = new Inner();
        i.show();
    }

    public static void main(String[] args) {
        Outer obj = new Outer();
        obj.display();
    }
}
```

So the execution is:
```
main()
  ↓
create Outer object
  ↓
obj.display()
  ↓
Inner class is available inside display()
  ↓
create Inner object
  ↓
i.show()
  ↓
Hello
```

#### Important Rule 🔥

A local inner class can **only be accessed inside the method/block where it is declared**.

For example:
```
class Outer {

    void display() {

        class Inner {
            void show() {
                System.out.println("Hello");
            }
        }

        Inner i = new Inner();
        i.show();
    }

    public static void main(String[] args) {

        Outer obj = new Outer();
        obj.display();

        // Inner i = new Inner(); ❌
    }
}
```

This won't work
```
Inner i = new Inner();
```

inside `main()` because `Inner` is **local to `display()`**.

`main()` has no access to that local class.

#### Local inner Class accessing outer variables

```
class Outer {

    int x = 10;

    void display() {

        class Inner {

            void show() {
                System.out.println(x);
            }
        }

        Inner i = new Inner();
        i.show();
    }

    public static void main(String[] args) {

        Outer obj = new Outer();
        obj.display();
    }
}
```

Output:

```
10
```

The local inner class can access the outer class's instance variable.

#### Local Variable Rule

A local Inner  class can also access a local  variable of the enclosing method 
if that variable is final or effectively final.

```
class Outer {

    void display() {

        int x = 10;

        class Inner {

            void show() {
                System.out.println(x);
            }
        }

        Inner i = new Inner();
        i.show();
    }

    public static void main(String[] args) {

        Outer obj = new Outer();
        obj.display();
    }
}
```
This works because x is never changed.

But :
```
class Outer {

    void display() {

        int x = 10;
             x=20;
        class Inner {

            void show() {
                System.out.println(x);
            }
        }

        Inner i = new Inner();
        i.show();
    }

    public static void main(String[] args) {

        Outer obj = new Outer();
        obj.display();
    }
}
```
This causes  a compilation error because you are modifying . 

##### But WHY does Java impose this rule?

Because local inner classes capture local variables, and Java requires captured local variables to have a stable value. Therefore, the variable must be final or effectively final.

In your first example:

```
int x = 10;

class Inner {
    void show() {
        System.out.println(x);
    }
}
```

`x` is **effectively final** because after:

```
int x = 10;
```

you never change it.

So Java allows `Inner` to use `x`.

---

But here in Example 2:

```
int x = 10;
x = 20;
```

you have **changed `x` after initialization**.

Therefore:

```
x = 10
   ↓
x = 20
   ↓
x is NOT effectively final
```

And because `Inner` tries to access `x`:

```
System.out.println(x);
```

Java gives a compilation error.

The key idea is **capturing**.

When you create the local inner class object:

```
Inner i = new Inner();
```

the inner class needs to remember the value of the local variable `x`.

Conceptually, Java treats it somewhat like:

```
method()
 ├── x = 10
 │
 └── Inner object
       └── captured x = 10
```

The local variable `x` belongs to the method's local scope. Java doesn't let the inner class freely capture a variable whose value can keep changing.

So Java says:

> **If you're going to capture a local variable, its value must not change.**

That's why:

```
int x = 10;       // ✅ effectively final
```
works

while:

```
int x = 10;
x = 20;           // ❌ no longer effectively final
```
doesn't.


##### You can explicitly make it final as well:
Code Snippet:
```
final int x = 10;

class Inner {
    void display() {
        System.out.println(x); // ✅
    }
}
```

The **biggest thing to remember**:

> **If the class is declared inside a method, it is a local inner class, and you can use it only within that method/block.**

### Anonymous Inner Class

An anonymous inner class is an inner class that
- has no name
- is declared and instantiated at the same time
- is useful when you need a class only once

```
class Outer {

    public static void main(String[] args) {

        Outer obj = new Outer() {

            void show() {
                System.out.println("Hello");
            }

        };

        obj.show();
    }
}
```

Here:
```
new Outer() {

    void show() {
        System.out.println("Hello");
    }

};
```
creates an anonymous subclass of Outer.
There is no class name.

####  The important idea

Look at this:

```
class A {
    void show() {
        System.out.println("A");
    }
}
```

Normally:

```
class B extends A {
    void show() {
        System.out.println("B");
    }
}
```

Then:

```
A obj = new B();
```

But if you only need `B` once, you can avoid creating `B`:

```
A obj = new A() {

    void show() {
        System.out.println("B");
    }

};
```

That's an **anonymous inner class**.

You're essentially saying:

> "Create a subclass of `A` right here, override `show()`, but I don't need to give this subclass a name."

---

#### Example

```
class Animal {

    void sound() {
        System.out.println("Animal sound");
    }
}

class Test {

    public static void main(String[] args) {

        Animal a = new Animal() {

            void sound() {
                System.out.println("Dog barks");
            }

        };

        a.sound();
    }
}
```

Output:

```
Dog barks
```

##### What happened?

This:

```
Animal a = new Animal() {

    void sound() {
        System.out.println("Dog barks");
    }

};
```

creates an unnamed class that **extends `Animal`**.

Conceptually, Java treats it somewhat like:

```
class SomeAnonymousClass extends Animal {

    void sound() {
        System.out.println("Dog barks");
    }
}
```

But you never write `SomeAnonymousClass`.


#### Anonymous class can override methods

```
class Animal {

    void sound() {
        System.out.println("Animal sound");
    }

    void eat() {
        System.out.println("Animal eats");
    }
}

class Test {

    public static void main(String[] args) {

        Animal a = new Animal() {

            void sound() {
                System.out.println("Dog barks");
            }

            void eat() {
                System.out.println("Dog eats");
            }

        };

        a.sound();
        a.eat();
    }
}
```

Output:

```
Dog barks
Dog eats
```

#### Anonymous class can have its own method

```
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Test {

    public static void main(String[] args) {

        Animal a = new Animal() {

            void sound() {
                System.out.println("Dog barks");
            }

            void run() {
                System.out.println("Dog runs");
            }

        };

        a.sound();
    }
}
```

Output:

```
Dog barks
```

You **cannot** do:

```
a.run();
```

because the reference type is:

```
Animal a
```

and `Animal` doesn't have a `run()` method.


#### Anonymous Inner Class and Interface

```
@FunctionalInterface
interface A {
    void show();
}

public class Demo {

    public static void main(String[] args) {

        A obj = new A() {

            @Override
            public void show() {
                System.out.println("in show");
            }
        };

        obj.show();
    }
}
```

Output:
```
in show
```

## Inner class and `this` keyword

```
class Outer {

    int x = 10;

    class Inner {

        int x = 20;

        void display() {
            System.out.println(x);
            System.out.println(this.x);
            System.out.println(Outer.this.x);
        }
    }
}
```

Output:

```
20
20
10
```

Why?

```
x
```

means the nearest `x`.

```
this.x
```

means the **Inner object's** `x`.

```
Outer.this.x
```

means the **Outer object's** `x`.

## Inner class and static
A normal inner class cannot generally declare static members, with some modern Java exceptions for constant/static declarations and newer language rules. For interview fundamentals, remember:

```
class Outer {

    class Inner {

        static int x; // traditionally ❌
    }
}
```

The important reason is that a normal inner class is associated with an **instance of the outer class**.

A static nested class doesn't have that restriction:

```
class Outer {

    static class Inner {

        static int x = 10; // ✅
    }
}
```

## Access modifiers
Nested/member inner classes can use:

```
public
protected
private
default
```

For example:

```
class Outer {

    private class Inner {

    }
}
```

That's valid.

A top-level class cannot be private, but a member class can be private.

## Inner Class vs Inheritance

Don't confuse these concepts.

### Inheritance

```
Dog IS-A Animal
```

```
class Dog extends Animal
```

### Inner class

```
Car HAS-A/contains Engine
```

```
class Car {
    class Engine {
    }
}
```

An inner class isn't automatically inheritance.
# Interfaces

## What is interface

An interface is a contract that specifies behavior implementing classes must provide.

Basic Example:
```
interface Animal
{
void sound();
}
```

Then:
```
class Dog implements Animal {

    @Override
    public void sound() {
        System.out.println("Bark");
    }
}
```
Here:
```
Animal
  │
  │ implements
  ↓
Dog
```
The interface says:
"Any class that implements me must provide sound()."

## Implements keyword

For interfaces, a class uses:
```
implements
```

Example:
```
class Dog implements Animal {
}
```
You don't write
```
class Dog extends Animal
```
When Animal is an interface.

Remember:
```
Class → Class
extends

Class → Interface
implements

Interface → Interface
extends
```

For example:
```
interface A {
}

interface B extends A {
}

class C implements B {
}
```

## Why do we need interfaces

Suppose:
```
class Dog {
    void sound() {
        System.out.println("Bark");
    }
}

class Cat {
    void sound() {
        System.out.println("Meow");
    }
}
```
Both have `sound()`, but they implement it differently.

We can define a common contract:

```
interface Animal {

    void sound();
}
```

Then:

```
class Dog implements Animal {

    public void sound() {
        System.out.println("Bark");
    }
}
```

```
class Cat implements Animal {

    public void sound() {
        System.out.println("Meow");
    }
}
```

Now we can say:

> **Dog and Cat both promise to provide `sound()`**

whole code:
```
interface Animal {
    void sound();
    void eat();
}

class Dog implements Animal {
    public void sound() {
        System.out.println("Dog barks");
    }

    public void eat() {
        System.out.println("Dog eats");
    }

    public void run() {
        System.out.println("Dog runs");
    }
}

class Cat implements Animal {
    public void sound() {
        System.out.println("Cat meows");
    }

    public void eat() {
        System.out.println("Cat eats");
    }

    public void climb() {
        System.out.println("Cat climbs");
    }
}

public class Main {
    public static void main(String[] args) {

        Animal a1 = new Dog();
        Animal a2 = new Cat();

        a1.sound();   // Dog barks
        a1.eat();     // Dog eats

        a2.sound();   // Cat meows
        a2.eat();     // Cat eats
    }
}
```

## Interface Reference

This is extremely important.

```
interface Animal {

    void sound();
    void eat();
}
```

```
class Dog implements Animal {

 public void sound() {
        System.out.println("Dog barks");
    }

    public void eat() {
        System.out.println("Dog eats");
    }

    public void run() {
        System.out.println("Dog runs");
    }
}
```

Then:

```
Animal a1 = new Dog();

a1.sound();
```

Output:

```
 Dog barks
```

The reference type is:

```
Animal
```

The actual object is:

```
Dog
```

At runtime, Java executes:

```
Dog.sound()
```

That's runtime polymorphism.

## interface methods

The traditional interface method:

```
interface Animal {

    void sound();
}
```

is implicitly:

```
public abstract void sound();
```

So:

```
void sound();
```

means:

```
public abstract void sound();
```

You don't have to write `public abstract`.

## Implementing method must be `public`

```
interface Animal {

    void sound();
}
```
This method is implicitly
```
interface Animal {

    void sound();
}
```
so this is valid:
```
class Dog implements Animal {

    public void sound() {
        System.out.println("Bark");
    }
}
```
But this is not
```
class Dog implements Animal {

    void sound() {       // ❌
        System.out.println("Bark");
    }
}
```

why because you are reducing the access level from:
```
public
 ↓
default
```
Java doesn't allow that when implementing an interface method.

## Interface variables

```
interface Animal {

    int legs = 4;
}
```

```
public static final int legs = 4;
```

So:
```
Animal.legs
```
is valid

But:
```
Animal.legs = 5;   // ❌
```
because its final

> **All variables declared directly inside an interface are implicitly `public static final`.**

They are constants.

###  interface Variables 

Always:

```
public static final
```

You **cannot change** that.
###  Interface methods Keywords

It depends on the type of method.

#### 1. Abstract method

```
interface Animal {
    void sound();
}
```

---
This is:

```
public abstract void sound();
```


#### 2. `default` method

```
interface Animal {
    default void eat() {
        System.out.println("Eating");
    }
}
```

`default` means **the interface gives the method a body**.

It is also implicitly `public`.

```
class Dog implements Animal {
    public void eat() { }       // ✅
}
```

---

#### 3. `static` method

```
interface Animal {
    static void info() {
        System.out.println("Animal");
    }
}
```

It is implicitly `public`, but **you cannot override it**.

```
class Dog implements Animal {
    // This does NOT override Animal.info()
}
```

---

#### 4. `private` method

```
interface Animal {
    private void helper() {
        System.out.println("Helper");
    }
}
```

This is allowed, but it is **actually private**.

It is only usable inside the interface and cannot be overridden.

### 🔥 Final picture

```
INTERFACE VARIABLES
→ public static final
→ cannot change

INTERFACE METHODS

abstract  → public abstract
default   → public default
static    → public static
private   → private
```

And when you're talking specifically about **overriding/implementing**:

```
interface abstract/default → class implementation
             public        → public only
```

## Interfaces cannot have instance variables
You cannot have:

```
interface Animal {

    int age;   // ❌
}
```

because interface fields are constants and must be initialized.

## Multiple Inheritance
The big reason why interfaces exist

Java does not allow:
```
class C extends A, B { }  // ❌
```
 A class cannot extend multiple classes.

Why?

The **Diamond Problem**.

Imagine:

```
       A
      / \
     B   C
      \ /
       D
```

Suppose A has:

```
void show()
```

B and C both override it.

Now D inherits from both.

Which `show()` should D use?

Ambiguous.

Java avoids this with classes.

## Creating a interface object
No.
```
Animal a = new Animal();   // ❌
```

An interface doesn't provide a concrete implementation by itself.

But:

```
Animal a = new Dog();
```

is completely valid.

This is **upcasting + polymorphism**.

### Java allows multiple interfaces

#### Example 1
```
interface A {
    void show();
}
```

```
interface B {
    void display();
}
```

```
class C implements A, B {

    public void show() {
        System.out.println("Show");
    }

    public void display() {
        System.out.println("Display");
    }
}
```

So:

```
Class → multiple interfaces
```

is allowed.
#### Example 2
If **both interfaces have the same method**, the implementing class only needs **one implementation**`

```
interface A {
    void show();
}

interface B {
    void show();
}

class C implements A, B {

    public void show() {
        System.out.println("Hello");
    }
}
```

✅ This works.

##### Why?

Both `A` and `B` are demanding the same thing:

```
A → show()
B → show()
```

`C` provides one `show()` that satisfies **both contracts**.

```
A a = new C();
a.show();       // Hello

B b = new C();
b.show();       // Hello

C c = new C();
c.show();       // Hello
```

All three call the **same `C.show()`**.

##### What if they have the same method but different return types?
```
interface A {
    int show();
}

interface B {
    String show();
}
```

```
class C implements A, B {   // ❌ ERROR
}
```

Java can't have:

```
int show()
String show()
```

It provides an error

##### If both interfaces have the **same `default` method**?
```
interface A {
    default void show() {
        System.out.println("A");
    }
}

interface B {
    default void show() {
        System.out.println("B");
    }
}

class C implements A, B {
}
```

❌ **Compile-time error.**

Why?

Java doesn't know whether `C.show()` should come from `A` or `B`.

```
        A                 B
        │                 │
     show()            show()
        │                 │
        └───────┬─────────┘
                ↓
                C
             ??????
```

So Java says:

> **C must resolve the conflict.**

###### C overrides it

The easiest solution:

```
class C implements A, B {

    public void show() {
        System.out.println("C");
    }
}
```

Now there is no ambiguity.
```
C obj = new C();

obj.show();     // C
```

######  C can choose A's default

You can specifically tell Java:

> "I want A's version."

```
class C implements A, B {

    public void show() {
        A.super.show();
    }
}
```

Output:

```
A
```

Similarly:

```
class C implements A, B {

    public void show() {
        B.super.show();
    }
}
```

Output:

```
B
```


### Usage
```
interface Camera {
    void takePhoto();
}

interface GPS {
    void navigate();
}

class Phone implements Camera, GPS {

    public void takePhoto() {
        System.out.println("Taking photo");
    }

    public void navigate() {
        System.out.println("Navigating");
    }
}
```

## Interface can extend an interface
```
interface Animal {
    void eat();
}
```

```
interface Dog extends Animal {
    void bark();
}
```

Now:

```
class Labrador implements Dog {

    public void eat() {
        System.out.println("Eating");
    }

    public void bark() {
        System.out.println("Bark");
    }
}
```

So:

```
Interface → Interface
extends
```

## Interface can extend multiple inheritances
This is allowed:

```
interface A {
    void a();
}

interface B {
    void b();
}

interface C extends A, B {
    void c();
}
```

Then:

```
class Test implements C {

    public void a() {}
    public void b() {}
    public void c() {}
}
```

This gives:

```
      A       B
       \     /
        \   /
          C
          |
        Test
```

## Abstract class implementing an interface

```
interface Animal {
    void sound();
}
```

```
abstract class Dog implements Animal {

}
```

This is valid.

Here dog doesn't need to implement sound 
because dog is itself abstract.

Later:
```
class Labrador extends Dog {

    public void sound() {
        System.out.println("Bark");
    }
}
```
So the implementation responsibility can be passed down.


## Interface + `default` methods

Modern java allows default methods
```
interface Animal
{
default void eat()
{
System.out.println("Eating");
}
}
```
Now a class doesn't have to implement eat().
```
class Dog implements Animal {
}
```
Then:
	
```
Dog d = new Dog();
d.eat();
```

Output:
```
Eating
```
This was introduced in java 8.

## Why were Default methods introduced in java8?

### Reason 1

Default methods were introduced to allow developers to add new methods to existing
interfaces without breaking the classes that already implement them.

Before java 8 interfaces could have abstract but not implemented instance methods.
so if a new abstract method was added to an existing interface, every implementing class would have to implement it.

### The problem here:

Imagine you have an interface
```
interface Vehicle {
    void start();
}
```

And two classes implement it:
```
class Car implements Vehicle {
    public void start() {
        System.out.println("Car starts");
    }
}

class Bike implements Vehicle {
    public void start() {
        System.out.println("Bike starts");
    }
}
```
Everything works fine.

Now, suppose we want to add a new method called `stop()` to the `Vehicle` interface.

```
interface Vehicle {
    void start();
    void stop();  // New method
}
```

now this is gonna be the problem

Both `Car` and `Bike` must now implement `stop()`. If an interface is implemented by hundreds of classes across different projects, adding a single abstract method can break existing code.

This is called a backward compatibility problem.

### The solution:

Java 8 introduced the `default` keyword, allowing an interface to provide a method with an implementation.

```
interface Vehicle {
    void start();

    default void stop() {
        System.out.println("Vehicle stopped");
    }
}
```

Now, the existing `Car` and `Bike` classes don't need to implement `stop()`.

```
class Car implements Vehicle {
    public void start() {
        System.out.println("Car starts");
    }
}
```

```
Car c = new Car();
c.start();
c.stop();
```

Output:

```
Car starts
Vehicle stopped
```

The `Car` class automatically inherits the default implementation of `stop()`.

If a class needs different behavior, it can override the default method.

```
class Car implements Vehicle {
    public void start() {
        System.out.println("Car starts");
    }

    @Override
    public void stop() {
        System.out.println("Car stops safely");
    }
}
```


### Reason 2
### The second major reason: Functional enhancements in Java 8

Java 8 introduced the Stream API and several new methods to existing collection-related interfaces.

For example, the `Collection` interface gained methods such as `stream()` and `parallelStream()`.

```
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

numbers.stream()
       .filter(n -> n % 2 == 0)
       .forEach(System.out::println);
```

How could Java add these methods to existing interfaces without forcing every collection implementation to rewrite its code?

Default methods made this possible. Existing implementations could receive the new behavior while remaining compatible with older code.


## Can a Class Override a Default Method?

Yes.

```
interface Animal {

    default void eat() {
        System.out.println("Animal eats");
    }
}
```

```
class Dog implements Animal {

    @Override
    public void eat() {
        System.out.println("Dog eats");
    }
}
```

The class's implementation wins.

so when you create a Dog object and call eat you get Dog eats but not animal eats.

## when two interfaces have same default method?

Interface Inheritance and Default Method Conflict

The class must override the method by this we resolve the conflict and now there is no ambiguity.
You can also explicitly choose a default implementation.
by `InterfaceName.super.method()`
```
interface A {
    default void show() {
        System.out.println("Default method from A");
    }
}

interface B {
    default void show() {
        System.out.println("Default method from B");
    }
}

class Test implements A, B {

    @Override
    public void show() {
    System.out.prinltn("Ovveriden method);
        A.super.show();
        B.super.show();
    }
}

public class Main {
    public static void main(String[] args) {
        Test obj = new Test();
        obj.show();
    }
}
```


```
Ovveriden method
Default method from A
Default method from B
```

## Static methods in interfaces

```
interface MathUtil {

    static void show() {
        System.out.println("Hello");
    }
}
```

Call it using:

```
MathUtil.show();
```

Not:

```
Dog d = new Dog();
d.show();   // ❌
```

Interface static methods belong to the **interface itself**.


### Can static interface methods be overridden?
No.
This is a common trap
```
interface A {

    static void show() {
        System.out.println("A");
    }
}
```

A class cannot override it:

```
class B implements A {

    static void show() {
        System.out.println("B");
    }
}
```

This creates a completely separate static method in `B`; it does **not** override `A.show()`.

Call:

```
A.show();
B.show();
```

They are separate methods.

## Private methods in interfaces

```
interface Animal {

    default void eat() {
        helper();
    }

    private void helper() {
        System.out.println("Helper");
    }
}
```

The private method is used internally by the interface.

It cannot be called from the implementing class.

### Note
An interface cannot have a constructor and it cannot be final.


## what if  a class and  interface have the same method?

```
class Parent {

    void show() {
        System.out.println("Parent");
    }
}
```


```
interface A {

    default void show() {
        System.out.println("A");
    }
}
```
Then:
```
class Child extends Parent implements A {
}
```

Now  the rule is
```
Class inheritance takes priority over interface default methods.
```
So when you do Child c=new child();
and call `c.show()`
you get output parent.

## Interface reference + polymorphism

```
interface Payment {

    void pay();
}
```

```
class UPI implements Payment {

    public void pay() {
        System.out.println("UPI");
    }
}
```


Then:

```
Payment p = new UPI();
p.pay();
```

Why is this powerful?

Your code can depend on:

```
Payment
```

rather than:

```
UPI
```

So later:

```
p = new CreditCard();
```

could work without changing code that only cares about the `Payment` contract.


## Rules for interface
### Implementing class

Must make the implementation:

```
public
```

### Interface cannot be instantiated

```
new Animal(); // ❌
```

### Class can implement multiple interfaces

```
class C implements A, B, C
```

### Interface can extend multiple interfaces

```
interface C extends A, B
```

### Class cannot extend multiple classes

```
class C extends A, B // ❌
```

### Interface doesn't have constructors

### Interface cannot be final

### Interface static methods aren't overridden

### Default-method conflicts must be resolved



## Functional interface(SAM/Simple abstract method)

A functional interface has exactly on abstract method.
It can still have:

- Multiple default methods.
    
- Multiple static methods.
    
- Private methods.
    
- Methods corresponding to public methods of `Object`, without those counting toward the functional method count.

Example:

```
@FunctionalInterface
interface Calculator {

    int add(int a, int b);

 default void display() {}

    static void info() {}

    private void helper() {}
}
```

It can have:

- One abstract method
- Any number of `default` methods
- Any number of `static` methods
- Private methods

The restriction is specifically on **abstract methods**.

 `@FunctionalInterface`
This annotation tells Java:

> "This interface is supposed to have exactly one abstract method."


If you add another abstract method:

```
@FunctionalInterface
interface Calculator {

    int add(int a, int b);

    int subtract(int a, int b);   // ❌
}
```

the compiler gives an error.


## Marker interface






# Enums  

An Enum(enumeration) is a special type in java used to define a fixed set of name constants.


For example you are building an application that  tracks the status of an order.

An order can have only these statuses:
- PENDING
- PROCESSING
- SHIPPED
- DELIVERED
- CANCELLED

**Using strings:**

```
String status = "PENDING";
status = "PENDNG"; // Typo — compiler won't catch it
```

**Using integers:**

```
int status = 1;
```

What does `1` represent? You need to remember the mapping.

Using an Enum:

```
enum OrderStatus {
    PENDING,
    PROCESSING,
    SHIPPED,
    DELIVERED,
    CANCELLED
}
```

Now:

```
public class Main
{
public static void main(String[]args)
{
OrderStatus status=OrderStatus.PENDING;
System.out.println(status);
}
}
```
Output:

```
PENDING
```

You can only assign values belonging to `OrderStatus`.


## Enum Dynamics

### **How are Enums different from normal classes?**

An Enum is just not a collection of strings or consonants.

Every Enum in java is  internally a special class and every Enum constant in an instance of that Enum class.

Consider :

```
enum Direction {
    NORTH,
    SOUTH,
    EAST,
    WEST
}
```

Conceptually, Java creates four predefined instances:

![[Pasted image 20261209180125.png]]

For example :

```
Direction d = Direction.NORTH;
```
Here ,d refers to the predefined NORTH Enum instance.

### Important points:

- Enums are implicitly subclasses of `java.lang.Enum`.
    
- An Enum cannot extend another class because Java classes have single inheritance.
    
- An Enum can implement interfaces.
    
- You cannot create Enum objects using `new`.
    
- Enum constants are implicitly `public static final`.


### Enum with Switch

```
enum Day {
    MONDAY,
    TUESDAY,
    WEDNESDAY,
    THURSDAY,
    FRIDAY,
    SATURDAY,
    SUNDAY
}

public class Main {
    public static void main(String[] args) {

        Day day = Day.MONDAY;

        switch(day) {

            case MONDAY:
                System.out.println("Start of the week");
                break;

            case SATURDAY:
            case SUNDAY:
                System.out.println("Weekend");
                break;

            default:
                System.out.println("Working day");
        }
    }
}
```

Output:

```
Start of the week
```

Notice that inside the switch, we write `MONDAY`, not `Day.MONDAY`

### Enum methods

Java provides several built in methods for Enums.


####  `values()`

Returns an array containing all Enum constants in declaration order.

```
enum Season {
    SUMMER,
    WINTER,
    RAINY
}

public class Main {
    public static void main(String[] args) {

        for (Season s : Season.values()) {
            System.out.println(s);
        }
    }
}
```

#### `valueOf()`

Converts a matching string into its Enum constant.

```
Season s = Season.valueOf("SUMMER");

System.out.println(s);
```

Output:

```
SUMMER
```

But:

```
Season s = Season.valueOf("summer");
```

This throws `IllegalArgumentException` because the match is case-sensitive.

#### `ordinal()`

Returns the zero-based position of an Enum constant.

```
System.out.println(Season.SUMMER.ordinal()); // 0
System.out.println(Season.WINTER.ordinal()); // 1
System.out.println(Season.RAINY.ordinal());  // 2
```

**Interview warning:** Avoid using `ordinal()` as a permanent identifier or storing it in a database. Changing the declaration order changes the ordinal values.

#### `name()`,getclass(),getSimpleName()
Returns the exact declared name of the Enum constant.

```
enum Season {
    SUMMER, WINTER, SPRING, AUTUMN
}

public class Main {
    public static void main(String[] args) {

        Season s = Season.SUMMER;

        String result = s.name();

        System.out.println(result);
        System.out.println(result.getClass().getSimpleName());
    }
}
```

**Output:**

```
SUMMER
String
```
##### **What's happening?**

- `s` refers to the Enum constant `Season.SUMMER`.
    
- `s.name()` returns `"SUMMER"` as a String.
    
- It returns the exact name declared in the Enum.

|`name()`|`toString()`|
|---|---|
|Returns the exact declared enum name.|Returns the string representation.|
|Cannot be overridden.|Can be overridden.|
|Always preserves the original constant name.|Can return a customized representation.|


For example:

```
enum Season {
    SUMMER;

    @Override
    public String toString() {
        return "Summer Season";
    }
}
```

```
Season s = Season.SUMMER;

System.out.println(s.name());
System.out.println(s.toString());
```

Output:

```
SUMMER
Summer Season
```

##### `getClass()`

- `getClass()` is a method inherited from the `Object` class.
- It returns a `Class` object representing the actual runtime class of an object.
- It helps identify which class an object belongs to.


```
class Student {
}

public class Main {
    public static void main(String[] args) {

        Student s = new Student();

        System.out.println(s.getClass());
    }
}
```

Output:

```
class Student
```

Notice that `getClass()` returns a `Class` object, not a String.

##### `getSimpleName()`

- `getSimpleName()` is a method of the `Class` class.
- It returns the class name as a simple String.
- It excludes the package name.


```
class Student {
}

public class Main {
    public static void main(String[] args) {

        Student s = new Student();

        System.out.println(s.getClass().getSimpleName());
    }
}
```

Output:

```
Student
```


### **Can Enums have constructors, variables and methods?**

**Yes! This is one of the most important parts of enums.**

Enums can contain:

- Instance variables
- Constructors
- Methods
- Abstract methods
- Implementations of interfaces

```
enum PaymentStatus {

    PENDING("Payment is waiting"),
    SUCCESS("Payment completed"),
    FAILED("Payment failed");

    private String message;

    PaymentStatus(String message) {
        this.message = message;
    }

    public String getMessage() {
        return message;
    }
}
```




### **Can each enum constant have different behavior

```
enum PaymentStatus {

    PENDING("Payment is waiting"),
    SUCCESS("Payment completed"),
    FAILED("Payment failed");

    private String message;

    PaymentStatus(String message) {
        this.message = message;
    }

    public String getMessage() {
        return message;
    }
}
```

Usage:

```
public class Main {
    public static void main(String[] args) {

        PaymentStatus status = PaymentStatus.SUCCESS;

        System.out.println(status);
        System.out.println(status.getMessage());
    }
}
```

Output:

```
SUCCESS
Payment completed
```

What's happening?

1. `PENDING`, `SUCCESS`, and `FAILED` are Enum constants.
2. Each constant is an object of `PaymentStatus`.
3. Each constant passes an argument to the Enum constructor.
4. The constructor initializes the instance variable for that particular constant.
5. We use `getMessage()` to retrieve that object's message.

**Important:** Enum constructors cannot be public or protected. They are effectively private, and you cannot instantiate Enum constants yourself.
### **Can each enum constant have different behavior?**

Yes
```
enum Operation {

    ADD {
        public int calculate(int a, int b) {
            return a + b;
        }
    },

    SUBTRACT {
        public int calculate(int a, int b) {
            return a - b;
        }
    },

    MULTIPLY {
        public int calculate(int a, int b) {
            return a * b;
        }
    };

    public abstract int calculate(int a, int b);
}
```

```
public class Main {
    public static void main(String[] args) {

        System.out.println(Operation.ADD.calculate(10, 5));
        System.out.println(Operation.SUBTRACT.calculate(10, 5));
        System.out.println(Operation.MULTIPLY.calculate(10, 5));
    }
}
```

### Enum implementing interface

```
interface Printable {
    void print();
}

enum Status implements Printable {

    ACTIVE,
    INACTIVE;

    @Override
    public void print() {
        System.out.println(this);
    }
}
```

```
Status s = Status.ACTIVE;
s.print();
```

Output:

```
ACTIVE
```

### Enums Vs Consonants
|Feature|`static final` constants|Enum|
|---|---|---|
|Fixed values|Yes|Yes|
|Type safety|Depends on declared type|Strongly typed|
|Can have methods|Yes, through containing class|Yes|
|Can have constructors|Containing class can|Yes, restricted|
|Predefined instances|Not necessarily|Yes|
|Switch support|Depends on constant type|Yes|
Example using constants:

```
class Status {
    public static final int PENDING = 1;
    public static final int SUCCESS = 2;
    public static final int FAILED = 3;
}
```

The problem is that:

```
int status = 100;
```

This is valid even though `100` isn't a defined status.

With Enum's, the compiler restricts the value to the defined Enum constants.


# Annotations

An **annotation is metadata that provides additional information about Java code.**

It does not directly change the business logic of your program. Instead, it gives information to the compiler, development tools, or frameworks that can inspect and process it.

Example:

```
@Override
public void display() {
    System.out.println("Hello");
}
```

Here, `@Override` tells the compiler:

"This method is intended to override a method inherited from a parent class."

If you accidentally write the wrong method signature, the compiler catches it.

```
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    @Override
    void sounds() {  // Compilation error
        System.out.println("Bark");
    }
}
```

Without `@Override`, Java would treat `sounds()` as a new method instead of warning you that you failed to override `sound()`.

**The key idea:** Annotations attach metadata to code, and some other mechanism can use that metadata.
## Types of annotations

**Java annotations**

```
1. Built-in annotations

Provided by Java itself.
Examples: @Override, @Deprecated, @SuppressWarnings

2. Meta-annotations

Annotations used to define or configure other annotations.
Examples: @Target, @Retention,@Documented,@Inherited

3. Custom annotations

Annotations that developers create themselves.
Example: @MyAnnotation
```

### Built in

#### **A.** `@Override`

Indicates that a method is intended to override a superclass method or implement an interface method.

```
class Parent {
    void show() {
        System.out.println("Parent");
    }
}

class Child extends Parent {

    @Override
    void show() {
        System.out.println("Child");
    }
}
```

Important:

- It is optional.
- It helps catch accidental method-signature mistakes.
- It does not itself perform overriding; Java's inheritance and method-dispatch rules do that.


#### **B.** `@Deprecated`

Marks an API as outdated or discouraged for use.

```
class Calculator {

    @Deprecated
    void oldMethod() {
        System.out.println("Old implementation");
    }

    void newMethod() {
        System.out.println("New implementation");
    }
}
```

If another class calls `oldMethod()`, the compiler or IDE can display a deprecation warning.

You can also provide a reason and replacement:

```
@Deprecated(since = "2.0", forRemoval = true)
void oldMethod() {
    // Old code
}
```

- `since` specifies when it was deprecated.
- `forRemoval` indicates whether it is intended to be removed in a future release.

#### `@SuppressWarnings`

Tells the compiler to suppress specified warnings in a particular scope.

```
import java.util.ArrayList;

class Main {

    @SuppressWarnings("unchecked")
    public static void main(String[] args) {

        ArrayList list = new ArrayList();

        list.add("Java");

        ArrayList<String> names = list;
    }
}
```

Here, the unchecked conversion warning is suppressed.

Common warning categories include:

- `"unchecked"`
    
- `"deprecation"`
    
- `"rawtypes"`


Don't use this to hide warnings without understanding them

#### **D.** `@FunctionalInterface`

Indicates that an interface is intended to be a functional interface.

```
@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}
```

A functional interface has exactly one abstract method.

Compilation error: two abstract methods.

### Meta

**Meta-annotations are annotations that are applied to other annotations.**

They define where an annotation can be used, how long it is retained, and how it behaves.

#### Target
Specifies where an annotation can be applied.

For example:
```
import java.lang.annotation.*;

@Target(ElementType.METHOD)
@interface MyAnnotation {
}
```

This annotation can be applied to the methods

**Step 1:** `@interface MyAnnotation`

```
@interface MyAnnotation {
}
```

This declares a custom annotation named `MyAnnotation`.

**Step 2:** `@Target`

```
@Target(ElementType.METHOD)
```

This specifies that `MyAnnotation` can only be applied to methods.

**Step 3: Using the annotation**

```
class Student {

    @MyAnnotation
    public void display() {
        System.out.println("Hello");
    }
}
```

Valid

Because `display()` is a method.

|ElementType|Where annotation can be applied|
|---|---|
|`TYPE`|Classes, interfaces, enums, annotation types|
|`METHOD`|Methods|
|`FIELD`|Instance and static fields|
|`CONSTRUCTOR`|Constructors|
|`PARAMETER`|Method or constructor parameters|
|`LOCAL_VARIABLE`|Local variables|
|`ANNOTATION_TYPE`|Other annotation declarations|
|`PACKAGE`|Packages|
|`TYPE_PARAMETER`|Generic type parameters|
|`TYPE_USE`|Uses of types|

#### Retention

Specifies how long an annotation is retained.

There are three retention policies:

##### SOURCE

The annotation exists only in the source code.

After compilation, the compiler discards the annotation. It won't be present in the compiled `.class` file.


```
import java.lang.annotation.*;

@Retention(RetentionPolicy.SOURCE)
@interface MyAnnotation {
}

class Student {

    @MyAnnotation
    void display() {
        System.out.println("Hello");
    }
}
```

Once compiled, `MyAnnotation` is not retained in the class file.

**Where is it useful?**

Tools that perform source-code checks or generate code during compilation.

##### CLASS

This is the default retention policy when you don't specify `@Retention`.

The annotation is stored in the compiled `.class` file, but Java does not make it available through runtime reflection.

```
@Retention(RetentionPolicy.CLASS)
@interface MyAnnotation {
}
```

The annotation survives compilation, but you cannot retrieve it through ordinary runtime reflection.


##### RUNTIME
The annotation is stored in the `.class` file and made available through reflection.

```
import java.lang.annotation.*;
import java.lang.reflect.*;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface MyAnnotation {
}

```


```

import java.lang.annotation.*;
import java.lang.reflect.*;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface MyAnnotation {
}

class Student {

    @MyAnnotation
    public void display() {
        System.out.println("Hello");
    }
}

public class Main {
    public static void main(String[] args) throws Exception {

        Method m = Student.class.getMethod("display");

        if (m.isAnnotationPresent(MyAnnotation.class)) {
            System.out.println("Annotation is present!");
        }
    }
}
```

**Output:**

```
Annotation is present!
```


####  Documented
Specifies that an annotation should be included in the generated Javadoc documentation of annotated elements.
```
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@interface MyAnnotation {
}
```


#### Inherited

Allows an annotation on a class be inherited by its subclass when queried through java's annotation inheritance API's.

```
@Inherited
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@interface Important {
}
```

Usage:

```
@Important
class Parent {
}

class Child extends Parent {
}
```

The annotation can be found on `Child` through:

```
Child.class.isAnnotationPresent(Important.class);
```

This returns `true`.

Important interview detail: `@Inherited` applies only to class inheritance. It does not automatically propagate annotations through overridden methods, fields, or implemented interfaces.


### Custom
Now let's create an annotation ourselves.

Suppose we want to mark certain methods as important.

```
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Important {
    String value();
}
```
We created an annotation called `Important`

It has an element named `value()` of type `String`.

We can use it:

```
class Student {

    @Important("Critical operation")
    void submitAssignment() {
        System.out.println("Assignment submitted");
    }
}
```

Here:

- `@interface` declares a custom annotation.
- `Important` is its name.
- `value()` is an annotation element.
- `"Critical operation"` is the value supplied to it.

You can also define multiple elements:

```
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface TaskInfo {

    String author();

    int priority();

    boolean completed() default false;
}
```

Usage:

```
class Project {

    @TaskInfo(
        author = "Santosh",
        priority = 1,
        completed = true
    )
    void buildProject() {
        System.out.println("Building project");
    }
}
```

Notice that `completed` has a default value, so you don't have to supply it every time.

**Annotation element types are restricted:** primitives, `String`, `Class`, enum types, annotation types, and single-dimensional arrays of these types are permitted. Arbitrary objects such as `ArrayList` cannot be annotation elements.

## Working of annotations

Creating an annotation does not automatically make your program perform an action.

For example:

```
@Important("Critical operation")
void submitAssignment() {
    System.out.println("Submitted");
}
```

The annotation itself does not execute any code.

To inspect it at runtime, we can use **Reflection**.

Reflection allows Java code to inspect classes, methods, fields, constructors, and their metadata at runtime

For Example:

```
import java.lang.annotation.*;
import java.lang.reflect.*;

// Creating a custom annotation
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Important {
    String value();
}

// Normal class
class Student {

    @Important("Critical operation")
    public void submitAssignment() {
        System.out.println("Submitted");
    }
}

// Main class
public class Main {

    public static void main(String[] args) throws Exception {

        Method method =
            Student.class.getMethod("submitAssignment");

        if (method.isAnnotationPresent(Important.class)) {

            Important annotation =
                method.getAnnotation(Important.class);

            System.out.println(annotation.value());
        }
    }
}
```

Output:

```
Critical operation
```

### **Step 1: Import statements**

```
import java.lang.annotation.*;
import java.lang.reflect.*;
```

We import two packages.

| Package                | Purpose                                                                             |
| ---------------------- | ----------------------------------------------------------------------------------- |
| `java.lang.annotation` | Provides annotation-related types such as `Retention`, `Target`, and `ElementType`. |
| `java.lang.reflect`    | Provides reflection-related types such as `Method`, `Field`, and `Constructor`      |


### **Step 2: Creating our custom annotation**

```
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Important {
    String value();
}
```

Let's break this down.

**A.** `@Retention(RetentionPolicy.RUNTIME)`

We want this annotation to be available at runtime.

Why?

Because later, we want to retrieve it using reflection.

**B.** `@Target(ElementType.METHOD)`

Our annotation can only be applied to methods.

**C.** `@interface Important`

We are declaring a custom annotation named `Important`.

**D.** `String value();`

This declares an annotation element.

It allows us to provide a String when using the annotation.

### **Step 3: Applying the annotation**

```
class Student {

    @Important("Critical operation")
    public void submitAssignment() {
        System.out.println("Submitted");
    }
}
```

We have a normal Java class called `Student`.

Inside it, we have a method called `submitAssignment()`.

We attach our custom annotation to that method:

```
@Important("Critical operation")
```

**Important:** At this point, Java has only attached metadata to the method. It has not executed any additional functionality because of the annotation.

### **Step 4: Getting the method using Reflection**

This is where things get interesting.

```
Method method =
    Student.class.getMethod("submitAssignment");
```

Let's understand each part.

**A.** `Student.class`

This obtains the `Class` object representing the Student class.

Remember:

```
Student obj = new Student();
obj.getClass();
```

And:

```
Student.class;
```

Both can give you a `Class` object representing Student. The second doesn't require creating an object.

**B.** `getMethod("submitAssignment")`

This retrieves the public method named `submitAssignment` from the Student class.

**C.** `Method method`

`Method` is a class from the Reflection API.

It represents a method and provides information about it.

So, after execution:

```
Method method =
    Student.class.getMethod("submitAssignment");
```

The variable `method` represents the `submitAssignment()` method.

### **Step 5: Checking whether the annotation exists**

```
if (method.isAnnotationPresent(Important.class)) {
```

This checks whether the method has the `Important` annotation.

It returns a boolean:

- `true` → Annotation is present.
    
- `false` → Annotation is absent.


In our example, the annotation is present, so the condition evaluates to `true`.

Notice:

```
Important.class
```

This represents the annotation type itself, not the annotation's String value.

### **Step 6: Retrieving the annotation**

```
Important annotation =
    method.getAnnotation(Important.class);
```

This retrieves the actual annotation instance associated with the method.

Think of it this way:

- `method` represents the method.
    
- `getAnnotation()` retrieves the requested annotation from that method.
    
- `annotation` holds the retrieved annotation reference.


### **Step 7: Retrieving the annotation value**

```
System.out.println(annotation.value());
```

Remember our annotation declaration?

```
@interface Important {
    String value();
}
```

We declared an element called `value`.

When we applied the annotation:

```
@Important("Critical operation")
```

We supplied `"Critical operation"` as its value.

Now:

```
annotation.value()
```

Retrieves that String.

Output:

```
Critical operation
```

Total flow
```
1. Create custom annotation
   @interface Important

2. Attach annotation
   @Important("Critical operation")

3. Retrieve method
   Student.class.getMethod(...)

4. Check annotation
   isAnnotationPresent(...)

5. Retrieve annotation
   getAnnotation(...)

6. Read annotation value
   annotation.value()

Output: Critical operation
```

Here:

- `Student.class` gives us a `Class` object representing the Student class.
- `getMethod()` is called on that `Class` object.
- It returns a `Method` object representing `submitAssignment()`

|Expression|What it represents|
|---|---|
|`Student.class`|Student class metadata|
|`Important.class`|Important annotation type metadata|
|`student.getClass()`|Runtime class of the student object|
|`getMethod()`|Retrieves method metadata|
|`getAnnotation()`|Retrieves annotation metadata|



|Annotation|Purpose|
|---|---|
|`@RestController`|Marks a class as a REST controller|
|`@GetMapping`|Maps HTTP GET requests to a method|
|`@Service`|Marks a service-layer component|
|`@Repository`|Marks a persistence-layer component|
|`@Component`|Marks a class as a Spring-managed component|
|`@Autowired`|Requests dependency injection|
|`@Entity`|Marks a JPA entity|
|`@Id`|Marks an entity's primary key|
|`@Override`|Checks that a method correctly overrides or implements a method|

| Concept               | Meaning                                          |
| --------------------- | ------------------------------------------------ |
| Annotation            | Metadata attached to program elements            |
| `@interface`          | Syntax for declaring an annotation type          |
| `@Target`             | Controls where an annotation can be used         |
| `@Retention`          | Controls how long it is retained                 |
| Reflection            | Inspects code metadata at runtime                |
| Annotation processing | Processes annotations, often at compile time     |
| `@Inherited`          | Allows certain class annotations to be inherited |


# Lambda Expressions

## Lambda

A lambda expression is a concise way to provide an implementation of a **functional interface**.


Basic syntax:

```
(parameters) -> expression
```

Or:

```
(parameters) -> {
    // statements
}
```

For example:

```
interface Greeting {
    void sayHello();
}
```

Traditionally, to provide an implementation:

```
public class Main {

    public static void main(String[] args) {

        Greeting g = new Greeting() {
            @Override
            public void sayHello() {
                System.out.println("Hello Java");
            }
        };

        g.sayHello();
    }
}
```

This is an anonymous class.

Now the same thing using a lambda:

```
public class Main {

    public static void main(String[] args) {

        Greeting g = () -> System.out.println("Hello Java");

        g.sayHello();
    }
}
```

Output:

```
Hello Java
```

Much shorter!

What exactly happened?

Look at the interface:

```
interface Greeting {
    void sayHello();
}
```

It has one abstract method:

```
void sayHello();
```

Our lambda:

```
() -> System.out.println("Hello Java")
```

provides the implementation of that method.

- `()` represents the method parameters. There are none here.
- `->` separates parameters from implementation.
- The expression on the right is the method body.

Important: A lambda does not work with just any interface. Its target type must be a functional interface.

##  Lambda syntax in detail

### Examples
#### **1. Two parameters – Both** `int` **– Returns an** `int`

##### **Syntax 1: Without parameter types and with** `return`

```
@FunctionalInterface
interface Calculator {
    int operate(int a, int b);
}

public class Main {
    public static void main(String[] args) {

        Calculator obj = (a, b) -> {
            return a + b;
        };

        System.out.println(obj.operate(10, 20));
    }
}
```

Output:

```
30
```

##### **Syntax 2: Without parameter types and without curly braces**

When the lambda contains only one expression, you can omit `{}` and `return`.

```
@FunctionalInterface
interface Calculator {
    int operate(int a, int b);
}

public class Main {
    public static void main(String[] args) {

        Calculator obj = (a, b) -> a + b;

        System.out.println(obj.operate(10, 20));
    }
}
```

Output:

```
30
```

##### **Syntax 3: With parameter types**

```
@FunctionalInterface
interface Calculator {
    int operate(int a, int b);
}

public class Main {
    public static void main(String[] args) {

        Calculator obj = (int a, int b) -> {
            return a + b;
        };

        System.out.println(obj.operate(10, 20));
    }
}
```

Output:

```
30
```

##### **Syntax 4: With parameter types, without curly braces**

```
@FunctionalInterface
interface Calculator {
    int operate(int a, int b);
}

public class Main {
    public static void main(String[] args) {

        Calculator obj = (int a, int b) -> a + b;

        System.out.println(obj.operate(10, 20));
    }
}
```

Output:

```
30
```

**Remember:** When specifying parameter types, specify them for both parameters. You cannot write `(int a, b)`.

|Parameters|Return type|Lambda syntax|
|---|---|---|
|Two|Value|`(a, b) -> a + b`|
|Two|Value|`(a, b) -> { return a + b; }`|
|Two|void|`(a, b) -> System.out.println(a + b)`|
|Two|void|`(a, b) -> { System.out.println(a + b); }`|
|One|Value|`a -> a * a`|
|One|Value|`(a) -> { return a * a; }`|
|One|void|`a -> System.out.println(a)`|
|One|void|`(int a) -> { System.out.println(a); }`|
|Zero|Value|`() -> 100`|
|Zero|Value|`() -> { return 100; }`|
|Zero|void|`() -> System.out.println("Hello")`|
|Zero|void|`() -> { System.out.println("Hello"); }`|

#### Rules
1. **Zero parameters:** Always use `()`.
2. **One parameter:** Parentheses are optional if you omit the parameter type.
3. **Multiple parameters:** Parentheses are mandatory.
4. **Single expression:** You can omit curly braces and `return` for value-returning lambdas.
5. **Multiple statements:** Use curly braces. If the functional interface returns a value, use an appropriate `return` statement.

## How does Java know which method the lambda implements?

This is called **target typing**.

Consider:

```
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}

public class Main {

    public static void main(String[] args) {

        Calculator c = (a, b) -> a + b;
    }
}
```

How does Java know that `a` and `b` are integers?

Because the compiler knows the target type is `Calculator`.

It looks at the single abstract method:

```
int calculate(int a, int b);
```

Therefore, it infers:

- `a` is an `int`.
    
- `b` is an `int`.
    
- The lambda must produce an `int`.
    

This is called **type inference**.

A lambda expression does not have a standalone functional-interface type. Its target functional-interface type comes from the context in which it is used.

For example:

```
Calculator c = (a, b) -> a + b;
```

The target type is `Calculator`.


## Java's built in Functional interfaces

Java provides several ready-made functional interfaces in the `java.util.function` package.

Instead of creating a new interface every time, you can use these.

### **Four Fundamental Functional Interfaces in Java**

```
1. Predicate

- Takes input → Returns boolean
- Used for conditions and filtering.
- Method: boolean test(T t)

2. Function

- Takes input → Returns output
- Used for transformation.
- Method: R apply(T t)

3. Consumer

- Takes input → Returns nothing.
- Used for performing an action.
- Method: void accept(T t)


4. Supplier

- Takes no input → Returns output.
- Used for supplying or generating values.
- Method: T get()
```


#### **A. Predicate**

A Predicate accepts an input and returns `true` or `false`.

```
import java.util.function.Predicate;

public class Main {

    public static void main(String[] args) {

        Predicate<Integer> isEven = n -> n % 2 == 0;

        System.out.println(isEven.test(10));
        System.out.println(isEven.test(7));
    }
}
```

Output:

```
true
false
```

The abstract method of Predicate is `test()`.

Predicate also provides useful methods:

```
Predicate<Integer> greaterThanTen = n -> n > 10;
Predicate<Integer> even = n -> n % 2 == 0;

Predicate<Integer> result = greaterThanTen.and(even);

System.out.println(result.test(20)); // true
System.out.println(result.test(8));  // false
```

Other composition methods include:

- `and()`
- `or()`
- `negate()`
#### **B. Function**

A Function accepts one input and produces one output.

```
import java.util.function.Function;

public class Main {

    public static void main(String[] args) {

        Function<Integer, Integer> square = n -> n * n;

        System.out.println(square.apply(5));
    }
}
```

Output:

```
25
```

Here:

```
Function<Integer, Integer>
```

The first `Integer` is the input type.

The second `Integer` is the output type.

Its abstract method is `apply()`.

#### **C. Consumer**

A Consumer accepts input but does not return anything.

```
import java.util.function.Consumer;

public class Main {

    public static void main(String[] args) {

        Consumer<String> print = name -> System.out.println(name);

        print.accept("Santosh");
    }
}
```

Output:

```
Santosh
```

Its abstract method is `accept()`.

#### **D. Supplier**

A Supplier doesn't accept any input but returns a value.

```
import java.util.function.Supplier;

public class Main {

    public static void main(String[] args) {

        Supplier<String> message = () -> "Hello Java";

        System.out.println(message.get());
    }
}
```

Output:

```
Hello Java
```

Its abstract method is `get()`.

We will learn about more of the functional interfaces later runnable, callable etc.

| Interface       | Input | Output  | Abstract method |
| --------------- | ----- | ------- | --------------- |
| `Predicate<T>`  | T     | boolean | `test()`        |
| `Function<T,R>` | T     | R       | `apply()`       |
| `Consumer<T>`   | T     | void    | `accept()`      |
| `Supplier<T>`   | None  | T       | `get()`         |

# Errors
In Java, errors in a program are commonly classified into three categories:

1. Compile-time errors
2. Runtime errors
3. Logical errors

Let's understand each with examples.

## **1. Compile-time errors**

These errors are detected by the compiler during compilation.

The compiler prevents the program from compiling successfully until the errors are fixed.

**Example 1: Syntax error**

```
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello") 
    }
}
```

Missing semicolon.

**Example 2: Type mismatch**

```
int age = "20";
```

You are assigning a String to an integer variable.

**Example 3: Undefined variable**

```
System.out.println(x);
```

If `x` has not been declared, the compiler reports an error.

Compilation fails

## **2. Runtime errors**

These errors occur while the program is executing.

The program successfully compiles, but an exception or error occurs during execution.

**Example 1: Arithmetic Exception**

```
int a = 10 / 0;
```

**Example 2: NullPointerException**

```
String s = null;
System.out.println(s.length());
```

**Example 3: ArrayIndexOutOfBoundsException**

```
int[] arr = {10, 20, 30};
System.out.println(arr[5]);
```

Program encounters an exception

##  **3. Logical errors**

These occur when your program executes successfully but produces an incorrect result because your logic is wrong.

**Example:**

```
public class Main {
    public static void main(String[] args) {

        int length = 10;
        int breadth = 5;

        int area = length + breadth;

        System.out.println(area);
    }
}
```

Output:

```
15
```

But the correct formula for the area of a rectangle is:

\[ Area = length \times breadth \]

The correct answer is `50`, not `15`.

The compiler doesn't report an error because the code is syntactically and type-wise valid


###  Note

Don't confuse these two:

- **Compile-time errors** are reported by the compiler.
- **Runtime exceptions** occur during execution.

Also, not every runtime failure is technically an exception. Java has `Error` subclasses too, such as `OutOfMemoryError` and `StackOverflowError`.



# Exception handling

## Exception

An exception is an event that disrupts the normal execution of a program.

```
public class Main {
    public static void main(String[] args) {

        int a = 10;
        int b = 0;

        int result = a / b;

        System.out.println(result);
        System.out.println("Program completed");
    }
}
```

Output:

```
Exception in thread "main" java.lang.ArithmeticException: / by zero
```

What happened?

1. Java executes `int a = 10`.
2. Java executes `int b = 0`.
3. Java tries to divide 10 by 0.
4. An `ArithmeticException` occurs.
5. Normal execution of the method stops.
6. The remaining statements are skipped because the exception is not handled.

This is where exception handling becomes useful.

Exception handling allows us to handle certain failures and continue execution where appropriate



## Java  Exception hierarchy

In Java, **all exceptions and errors originate from the** `Throwable` **class**, which is the root class of Java's exception-handling hierarchy.
![[Pasted image 20261213231825.png]]

```
                         Object
                            |
                        Throwable(root of hierarchy)
                            |
              +-------------+-------------+
              |                           |
          Exception                     Error
              |                           |
       +------+-------+             Common Errors
       |              |                  |
   Checked       RuntimeException       +-- OutOfMemoryError
  Exceptions         (Unchecked)        +-- StackOverflowError
       |              |                 +-- VirtualMachineError
       |              |                 +-- AssertionError
       |              |                 +-- NoClassDefFoundError
       |              |                 +-- ExceptionInInitializerError
       |              |
       |              +-- NullPointerException
       |              +-- ArithmeticException
       |              +-- ArrayIndexOutOfBoundsException
       |              +-- NumberFormatException
       |              +-- ClassCastException
       |              +-- IllegalArgumentException
       |              +-- IllegalStateException
       |
       +-- IOException
       |      |
       |      +-- FileNotFoundException
       |      +-- EOFException
       |
       +-- SQLException
       +-- ClassNotFoundException
       +-- InterruptedException
```


### **1. Throwable**

`Throwable` is the superclass of all classes that can be thrown using the `throw` keyword and caught using `catch`.

It has two direct subclasses:

1. Exception
2. Error


### **2. Exception**

Exceptions represent conditions that an application might want to handle.

Exception has two important categories:

|Category|Meaning|
|---|---|
|Checked exceptions|Compiler forces you to handle or declare them.|
|Unchecked exceptions|Compiler does not force you to handle them.|

#### **A. Checked Exceptions**

Examples:

- IOException
- FileNotFoundException
- SQLException
- ClassNotFoundException
- InterruptedException

#### **B. Unchecked Exceptions**

These are subclasses of `RuntimeException`.

Examples:

- NullPointerException
- ArithmeticException
- ArrayIndexOutOfBoundsException
- NumberFormatException
- ClassCastException
- IllegalArgumentException

### **3. Error**

Errors represent serious problems generally outside the application's ability to recover from normally.

Examples:

- OutOfMemoryError
- StackOverflowError
- VirtualMachineError
- AssertionError

Errors are also unchecked because the compiler doesn't force you to handle or declare them.


**Throwable**

**Exception** — Checked + Unchecked

- **Checked:** Exception subclasses other than `RuntimeException` and its subclasses.
- **Unchecked:** `RuntimeException` and its subclasses.


**Error** — Unchecked

- Its subclasses are unchecked.




## **A. Checked Exceptions**

Checked exceptions are checked by the compiler.

You must either:

- Handle them using `try-catch`, or
- Declare them using `throws` and allow the caller to handle them.


Example:

```
import java.io.*;

public class Main {

    public static void main(String[] args) {

        FileReader file = new FileReader("data.txt");
    }
}
```

Compilation error because `FileReader` can throw the checked exception `FileNotFoundException`.

We can handle it:

```
import java.io.*;

public class Main {

    public static void main(String[] args) {

        try {
            FileReader file = new FileReader("data.txt");
        }
        catch (FileNotFoundException e) {
            System.out.println("File not found");
        }
    }
}
```

Other common checked exceptions:

|Exception|Typical situation|
|---|---|
|`IOException`|Input/output operation failure|
|`FileNotFoundException`|File cannot be opened|
|`SQLException`|Database operation failure|
|`ClassNotFoundException`|Requested class cannot be found by loading mechanism|
|`InterruptedException`|A thread is interrupted while waiting or sleeping|
## **B. Unchecked Exceptions**

Unchecked exceptions are not checked by the compiler.

They generally represent programming mistakes or invalid operations.

Example:

```
public class Main {

    public static void main(String[] args) {

        int a = 10 / 0;

    }
}
```

This compiles successfully but throws `ArithmeticException` at runtime.

Other examples:

|Exception|Typical situation|
|---|---|
|`NullPointerException`|Accessing a member through null|
|`ArithmeticException`|Invalid arithmetic operation|
|`ArrayIndexOutOfBoundsException`|Accessing an invalid array index|
|`NumberFormatException`|Invalid string-to-number conversion|
|`ClassCastException`|Invalid runtime type cast|
|`IllegalArgumentException`|Passing an invalid argument|

**Important:** All subclasses of `RuntimeException` are unchecked exceptions.

  Checked vs Unchecked Exceptions

| Feature                       | Checked                                                     | Unchecked                                  |
| ----------------------------- | ----------------------------------------------------------- | ------------------------------------------ |
| Checked by compiler           | Yes                                                         | No                                         |
| Handling/declaration required | Yes                                                         | optional                                   |
| Parent category               | `Exception` (excluding RuntimeException and its subclasses) | `RuntimeException` and its subclasses      |
| Typical cause                 | External conditions                                         | Programming mistakes or invalid operations |
| Example                       | IOException                                                 | NullPointerException                       |

One important correction to a common misunderstanding:

**The compiler does not check whether your program will have runtime errors.**

It checks Java syntax, types, and language rules, including whether checked exceptions are handled or declared.

A program can compile successfully and still fail at runtime.


## **try-catch block**

The `try-catch` block is used to handle exceptions.

Syntax:

```
try {
    // Code that may throw an exception
}
catch (ExceptionType e) {
    // Exception handling code
}
```

Example:

```
public class Main {

    public static void main(String[] args) {

        try {
            int result = 10 / 0;
            System.out.println(result);
        }
        catch (ArithmeticException e) {
            System.out.println("Division by zero is not allowed");
        }
    }
}
```

### **How does execution work?**

1. Java enters the `try` block.
2. It executes statements normally until an exception occurs.
3. When an exception occurs, the remaining statements in that `try` block are skipped.
4. Java searches for a matching catch block.
5. The matching catch block executes.
6. Execution continues after the catch block.


### **Your important doubt: What if three statements throw three different exceptions?**

Consider:

```
public class Main {

    public static void main(String[] args) {

        try {
            int a = 10 / 0;             // ArithmeticException
            int[] arr = new int[3];
            System.out.println(arr[5]); // ArrayIndexOutOfBoundsException
            String s = null;
            System.out.println(s.length()); // NullPointerException
        }
        catch (ArithmeticException e) {
            System.out.println("Arithmetic exception");
        }
        catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Array exception");
        }
        catch (NullPointerException e) {
            System.out.println("Null exception");
        }
    }
}
```

Output:

```
Arithmetic exception
```

**Why don't all  catch blocks execute?**

Because the first statement throws `ArithmeticException`.

The remaining statements inside the `try` block are skipped. Java executes only the matching catch block.

The other two exceptions never occur because their statements are never reached.

If you want to handle all three independently, use separate `try-catch` blocks:

```
public class Main {

    public static void main(String[] args) {

        try {
            int a = 10 / 0;
        }
        catch (ArithmeticException e) {
            System.out.println("Arithmetic exception");
        }

        try {
            int[] arr = new int[3];
            System.out.println(arr[5]);
        }
        catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Array exception");
        }

        try {
            String s = null;
            System.out.println(s.length());
        }
        catch (NullPointerException e) {
            System.out.println("Null exception");
        }
    }
}
```

Output:

```
Arithmetic exception
Array exception
Null exception
```

Now each `try` block is independent, so all three failures can be encountered and handled.


### **Remember this interview concept**

| Situation                                      | Behaviour                                         |
| ---------------------------------------------- | ------------------------------------------------- |
| Exception occurs in `try`                      | Remaining statements in that try are skipped      |
| Matching `catch` found                         | That catch executes                               |
| Multiple catch blocks                          | Only the matching catch executes                  |
| After catch execution                          | Execution continues after the try-catch structure |
| Want to handle multiple independent exceptions | Use separate try-catch blocks                     |

**One important point:** Multiple `catch` blocks are designed to handle different possible exceptions, not multiple exceptions occurring sequentially in the same `try` block.

### **What if you write all three try blocks first and all catch blocks afterward?**

You cannot do this:

```
try {
    // First operation
}

try {
    // Second operation
}

catch (ArithmeticException e) {
    // Handle exception
}
catch (Exception e) {
    // Handle exception
}
```

Compilation error

In Java, every `catch` must immediately follow the `try` block it belongs to (or another catch/finally belonging to that same try).

## **Multiple catch blocks**

You can have multiple catch blocks for a single try block.

```
try {
    // Risky code
}
catch (ArithmeticException e) {
    // Handle arithmetic exception
}
catch (NullPointerException e) {
    // Handle null pointer exception
}
catch (Exception e) {
    // Handle other exceptions
}
```

Java executes the first matching catch block.

### **Important: Catch block ordering**

More specific exceptions must come before more general exceptions.

Correct:

```
try {
    int result = 10 / 0;
}
catch (ArithmeticException e) {
    System.out.println("Arithmetic exception");
}
catch (Exception e) {
    System.out.println("General exception");
}
```

Incorrect:

```
try {
    int result = 10 / 0;
}
catch (Exception e) {
    System.out.println("General exception");
}
catch (ArithmeticException e) {
    System.out.println("Arithmetic exception");
}
```

Why compilation error?

Because `Exception` is the parent of `ArithmeticException`.

The first catch block already catches arithmetic exceptions. Therefore, the second catch block is unreachable.

**Interview rule:** Always place child exceptions before parent exceptions.

### **Multi-catch**

If multiple exception types need the same handling, Java allows you to combine them using `|`.

```
try {
    // Risky code
}
catch (ArithmeticException | NullPointerException e) {
    System.out.println("Invalid operation");
}
```

This avoids writing duplicate catch blocks.


## **finally block**

The `finally` block contains cleanup code that normally executes whether an exception occurs or not.

Syntax:

```
try {
    // Risky code
}
catch (Exception e) {
    // Handle exception
}
finally {
    // Cleanup code
}
```

Example without an exception:

```
public class Main {

    public static void main(String[] args) {

        try {
            System.out.println("Inside try");
        }
        catch (Exception e) {
            System.out.println("Inside catch");
        }
        finally {
            System.out.println("Inside finally");
        }
    }
}
```

Output:

```
Inside try
Inside finally
```

Example with an exception:

```
public class Main {

    public static void main(String[] args) {

        try {
            int result = 10 / 0;
        }
        catch (ArithmeticException e) {
            System.out.println("Exception handled");
        }
        finally {
            System.out.println("Finally executed");
        }
    }
}
```

Output:

```
Exception handled
Finally executed
```

### **What if there is no catch block?**

You can write `try-finally` without a catch block.

```
try {
    System.out.println(10 / 0);
}
finally {
    System.out.println("Cleanup");
}
```

The `finally` block executes, and the exception propagates to the caller if it is not handled.

**Output:**

```
Cleanup
Exception in thread "main" java.lang.ArithmeticException: / by zero
```

### **What if the try block has a return statement?**

```
public class Main {

    static int test() {

        try {
            return 10;
        }
        finally {
            System.out.println("Finally executed");
        }
    }

    public static void main(String[] args) {
        System.out.println(test());
    }
}
```

Output:

```
Finally executed
10
```

The `finally` block executes before the method actually returns.

### **Can finally ever fail to execute?**

Yes. The common statement "finally always executes" is not technically absolute.

Examples where it might not execute:

- JVM terminates using `System.exit()`.
- The process is forcibly terminated.
- The machine crashes.
- The JVM itself fails before it can execute the block.

### **Important interview trap: return inside finally**

```
public class Main {

    static int test() {
        try {
            return 10;
        }
        finally {
            return 20;
        }
    }

    public static void main(String[] args) {
        System.out.println(test());
    }
}
```

**Output:**

```
20
```

**Explanation:**

1. `try` executes `return 10`. The return is pending; the method hasn't returned yet.
2. Before completing the return, Java executes the `finally` block.
3. `finally` executes `return 20`.
4. This overrides the pending `return 10`.

Therefore, the method returns **20**.

Remember: Avoid `return` inside `finally` because it can suppress a pending exception as well as override a pending return.

## Catching errors

In Java, you can catch an `Error` using a normal `try-catch` block because `Error` extends `Throwable`.

errors with throw
### **Example**

```
public class Main {
    public static void main(String[] args) {

        try {
            throw new OutOfMemoryError("Memory exhausted");
        }
        catch (OutOfMemoryError e) {
            System.out.println("Error caught: " + e.getMessage());
        }

        System.out.println("Program continues...");
    }
}
```

**Output:**

```
Error caught: Memory exhausted
Program continues...
```

### **Can we catch all Errors using** `catch (Error e)`**?**

Yes.

```
try {
    // Some code
}
catch (Error e) {
    System.out.println("An error occurred");
}
```

This catches `Error` and its subclasses.

### **Can we catch both Exceptions and Errors?**

Yes. You can even catch both using `Throwable`.

```
try {
    // Some code
}
catch (Throwable t) {
    System.out.println("Something went wrong");
}
```

Because both `Exception` and `Error` extend `Throwable`.

### **Important interview point**

| Catch block                  | What it catches                         |
| ---------------------------- | --------------------------------------- |
| `catch (Exception e)`        | Exceptions, including RuntimeExceptions |
| `catch (RuntimeException e)` | RuntimeExceptions and subclasses        |
| `catch (Error e)`            | Errors and subclasses                   |
| `catch (Throwable t)`        | Both Exceptions and Errors              |

Important

Although Java allows you to catch Errors, you generally should not catch them to attempt normal recovery. Errors often indicate serious JVM or resource problems, such as memory exhaustion.

**Remember:** Catching an Error is legal. Recovering safely from an Error is a different matter.

### throws with error

```
public class Main {

    static void method() throws OutOfMemoryError {
        throw new OutOfMemoryError("Memory exhausted");
    }

    public static void main(String[] args) {
        try {
            method();
        }
        catch (OutOfMemoryError e) {
            System.out.println("Error caught");
        }
    }
}
```

This compiles and runs.

 **Why?**

Because:

- `throws` can declare any subclass of `Throwable`.
- Checked exceptions must be caught or declared
- Unchecked exceptions and Errors do not need to be caught or declared.

**Interview takeaway**

|Type|Can use `throws`?|Must declare?|
|---|---|---|
|Checked Exception|Yes|Yes, if not caught|
|RuntimeException|Yes|No|
|Error|Yes|No|

**Important:** `throws` declares that a method may propagate an Error. It does not handle the Error.

## throw vs throws

They sound similar but have different purposes.

### **A. throw**

`throw` is used to explicitly throw an exception.

```
public class Main {

    public static void main(String[] args) {

        int age = 15;

        if (age < 18) {
            throw new ArithmeticException("Not eligible");
        }

        System.out.println("Eligible");
    }
}
```

Output:

```
Exception in thread "main" java.lang.ArithmeticException: Not eligible
```

Here, we are manually creating and throwing an exception object.

Syntax:

```
throw new ExceptionType("Message");
```

When the `throw` keyword is used, Java **explicitly throws an exception object**, interrupting the normal flow of execution.

Here's what happens step by step:

1. An exception object is created or an existing exception object is selected.
2. The `throw` statement throws that object.
3. Normal execution of the current block stops immediately.
4. Java searches for a matching `catch` block.
5. If a matching `catch` is found, it handles the exception. Otherwise, the exception propagates to the calling method.
6. If nobody handles it, the thread terminates with an uncaught exception

#### **Example**

```
public class Main {
    public static void main(String[] args) {

        System.out.println("Start");

        throw new ArithmeticException("Invalid operation");

        // System.out.println("End"); // Unreachable code
    }
}
```

**Output:**

```
Start
Exception in thread "main" java.lang.ArithmeticException: Invalid operation
```

You can throw either:

1. A newly created exception object.
2. An existing exception object.

#### **1. Throwing a new exception**

```
public class Main {
    public static void main(String[] args) {
        throw new ArithmeticException("Invalid calculation");
    }
}
```

Output:

```
Exception in thread "main" java.lang.ArithmeticException: Invalid calculation
```

#### **2. Throwing an existing exception object**

Your example:

```
public class Main {
    public static void main(String[] args) {
        Exception e = new Exception("Something went wrong");

        throw e;
    }
}
```

Here is what happens:

1. `new Exception("Something went wrong")` creates an exception object.
2. The reference variable `e` stores its reference.
3. `throw e` explicitly throws that existing exception object.
4. Normal execution is interrupted.
5. If no matching `catch` block handles it, the exception propagates to the caller

####  Can we catch an explicitly thrown exception?

Absolutely!

```
public class Main {
    public static void main(String[] args) {
        try {
            Exception e = new Exception("Something went wrong");
            throw e;
        }
        catch (Exception e) {
            System.out.println(e.getMessage());
        }

        System.out.println("Program continues");
    }
}
```

Output:

```
Something went wrong
Program continues
```


#### **Interview definition**

`throw` **is a Java keyword used to explicitly throw an exception object, disrupting the normal flow of program execution and transferring control to the appropriate exception handler.**



```
public class Main {
    public static void main(String[] args) {

        try {
            int age = 15;

            if (age < 18) {
                throw new ArithmeticException("Not eligible");
            }

            System.out.println("Eligible");

        }
        catch (ArithmeticException e) {
            System.out.println("Exception caught: " + e.getMessage());
        }

        System.out.println("Program continues...");
    }
}
```

**Output:**

```
Exception caught: Not eligible
Program continues...
```

Notice something important:

- `throw` creates the exception.
- `ArithmeticException` is thrown.
- Java searches for a matching catch block.
- The matching catch block executes.
- `Eligible` is never printed because execution leaves the try block immediately.
### throws

`throws` is used in a method declaration to specify exceptions that the method may propagate to its caller.

```
import java.io.*;

public class Main {

    static void readFile() throws IOException {

        FileReader file = new FileReader("data.txt");
    }

    public static void main(String[] args) {

        try {
            readFile();
        }
        catch (IOException e) {
            System.out.println("File error");
        }
    }
}
```

Here:

- `readFile()` declares that it may throw `IOException`.
- The caller handles the exception using `try-catch`.


```
import java.io.*;

public class Main {

    static void readFile() throws IOException {
        FileReader file = new FileReader("data.txt");
    }

    public static void main(String[] args) throws IOException {
        readFile();
    }
}
```

**What happens here?**

1. `FileReader` may throw `FileNotFoundException`.
2. `readFile()` declares `throws IOException`.
3. `main()` calls `readFile()`.
4. `main()` also declares `throws IOException`.
5. The exception can propagate to the JVM if nobody handles it.

Notice that `FileNotFoundException` is a subclass of `IOException`, so declaring `IOException` is sufficient.

#### **Why do we use** `throws`**?**

Suppose you have a method that performs a file operation.

You have two choices:

**Option A: Handle the exception inside the method**

```
import java.io.*;

public class Main {

    static void readFile() {
        try {
            FileReader file = new FileReader("data.txt");
        }
        catch (IOException e) {
            System.out.println("File operation failed");
        }
    }

    public static void main(String[] args) {
        readFile();
    }
}
```

Here, the method itself handles the exception.

**Option B: Declare the exception using** `throws`

```
import java.io.*;

public class Main {

    static void readFile() throws IOException {
        FileReader file = new FileReader("data.txt");
    }

    public static void main(String[] args) {
        try {
            readFile();
        }
        catch (IOException e) {
            System.out.println("File operation failed");
        }
    }
}
```

Here:

- `readFile()` doesn't handle the exception.
- It declares that it may throw an `IOException`.
- The responsibility is passed to its caller.
- `main()` handles it.


**This is the primary purpose of** `throws`**: transferring exception-handling responsibility to the calling method.**

#### **Can we declare multiple exceptions?**

Yes!

You can declare multiple exceptions separated by commas.

```
import java.io.*;
import java.sql.*;

public class Main {

    static void performOperation() throws IOException, SQLException {

        // Operations that may throw these exceptions
    }

    public static void main(String[] args) {
        try {
            performOperation();
        }
        catch (IOException | SQLException e) {
            System.out.println("Operation failed");
        }
    }
}
```

Syntax:

```
returnType methodName() throws Exception1, Exception2, Exception3 {
    // Code
}
```

#### **Does** `throws` **work with unchecked exceptions?**

Yes!

You can declare unchecked exceptions using `throws`.

```
public class Main {

    static void divide() throws ArithmeticException {
        int result = 10 / 0;
    }

    public static void main(String[] args) {
        divide();
    }
}
```

This compiles successfully.

Why?

Because `ArithmeticException` is unchecked. The compiler doesn't require you to handle it or declare it.

You can declare it if you want, but it is optional.

| Exception type | Can use `throws`? | Is declaration mandatory? |
| -------------- | ----------------- | ------------------------- |
| Checked        | Yes               | Yes, if not caught        |
| Unchecked      | Yes               | No(optional)              |

#### **Exception Propagation**

Exception propagation means an exception moves up the call stack until some method handles it.

Consider:

##### Case 1: Unchecked exceptions

```
public class Main {

    static void method3() {
        int result = 10 / 0;
    }

    static void method2() {
        method3();
    }

    static void method1() {
        method2();
    }

    public static void main(String[] args) {

        try {
            method1();
        }
        catch (ArithmeticException e) {
            System.out.println("Exception handled in main");
        }
    }
}
```

Output:

```
Exception handled in main
```

##### **What happens when the exception occurs?**

1. `method3()` attempts `10 / 0`.
2. Java throws an `ArithmeticException`.
3. `method3()` does not have a catch block.
4. The exception propagates back to `method2()`.
5. `method2()` also doesn't catch it, so it propagates to `method1()`.
6. `method1()` doesn't catch it either.
7. The exception reaches `main()`.
8. The `catch (ArithmeticException e)` block in `main()` catches it.

Note:
**You do NOT need to write** `throws` **in every method when dealing with unchecked exceptions.**

`ArithmeticException` is an unchecked exception because it extends `RuntimeException`.

Therefore, Java allows you to propagate it through multiple methods without declaring `throws`.

An exception doesn't have to be caught in the method where it occurs.

It can propagate up the call stack until:

- A matching catch block handles it.
- Or it reaches the JVM without being handled, resulting in abnormal termination

##### **Case 2: Checked exception**

```
import java.io.*;

public class Main {

    static void method3() throws IOException {
        throw new IOException("File problem");
    }

    static void method2() throws IOException {
        method3();
    }

    static void method1() throws IOException {
        method2();
    }

    public static void main(String[] args) throws IOException {
        method1();
    }
}
```

**Expected output (simplified):**

```
Exception in thread "main" java.io.IOException: File problem
    at Main.method3(Main.java:6)
    at Main.method2(Main.java:10)
    at Main.method1(Main.java:14)
    at Main.main(Main.java:18)
```

**Why do we need** `throws` **in every method?**

Because `IOException` is a checked exception.

Java checks at compile time whether checked exceptions are handled or declared.

Here's what happens:

1. `method3()` throws IO Exception.
2. `method3()` declares `throws IOException`, so the compiler allows it.
3. `method2()` calls `method3()`. It must either catch IO Exception or declare `throws IOException`
4. The same rule applies to `method1()`.
5. `main()` also declares `throws IOException`, so the compiler allows the exception to propagate to the JVM.

Compiles successfully

If you **neither catch nor declare a checked exception using** `throws`, Java produces a **compilation error**.

|`throw`|`throws`|
|---|---|
|Used to explicitly throw an exception.|Used to declare possible exceptions.|
|Used inside a method or block.|Used in a method or constructor declaration.|
|Followed by an exception object.|Followed by exception class names.|
|Throws one exception object at a time.|Can declare multiple exception types.|
|Transfers control to exception handling.|Passes responsibility to the caller.|



If its unchecked exception then it is not mandatory to use throws keyword same for errors because its subclasses are unchecked




### Note

**Rule 1:** `throws` **does not mean an exception will definitely occur.**
It only declares that the method may throw that exception.

**Rule 2:** `throws` **does not handle exceptions.**
It only declares or passes the responsibility to the caller.

**Rule 3: A method can declare an exception without explicitly throwing it.**

```
static void display() throws IOException {
    System.out.println("Hello");
}
```

This is legal, even though no exception is thrown in the method body.

**Rule 4: Constructors can also use** `throws`**.**

```
import java.io.*;

class Student {

    Student() throws IOException {
        FileReader file = new FileReader("data.txt");
    }
}
```

**Rule 5: The** `main()` **method can also declare** `throws`**.**

```
public static void main(String[] args) throws IOException {
    // Code
}
```

If an exception remains unhandled, it can propagate out of `main()` and terminate the application.

### `throws` and Method Overriding

#### The rule

> The overriding method may throw the **same** checked exception, a **subclass** of it, or **nothing**. It may never throw a **broader** or a **new, unrelated** checked exception.

Unchecked exceptions (`RuntimeException`, `Error` and their subclasses) have no restriction at all.

#### Why this rule exists

Java decides what the caller must handle based on the **reference type**, not the object type.

java

```java
Parent p = new Child();
p.display();   // compiler checks Parent's throws clause
```

The caller only prepared for what `Parent.display()` declares. If `Child` could throw something broader or unrelated, the caller would face a checked exception it never handled, and that would break polymorphism. So the compiler blocks it.

#### Case table (parent declares `throws IOException`)

|Child declares|Valid?|Reason|
|---|---|---|
|`throws IOException`|Yes|Same|
|`throws FileNotFoundException`|Yes|Subclass (narrower)|
|nothing|Yes|Fewer exceptions is always safe|
|`throws Exception`|No|Broader|
|`throws SQLException`|No|New, unrelated checked exception|
|`throws ArithmeticException`|Yes|Unchecked, no restriction|
|`throws IOException, SQLException`|No|`SQLException` is new|

#### Parent declares nothing

java

```java
class Parent {
    void display() { }
}

class Child extends Parent {
    void display() throws IOException { }   // compile error
}
```

If the parent declares no checked exception, the child cannot declare any checked exception. It can still declare unchecked ones.

#### Parent declares multiple exceptions

java

```java
class Parent {
    void display() throws IOException, SQLException { }
}

class Child extends Parent {
    void display() throws FileNotFoundException { }   // valid
}
```

The child may declare any subset, or subclasses of them.

#### Full working example

java

```java
import java.io.*;

class Parent {
    void display() throws IOException {
        System.out.println("Parent display");
    }
}

class Child extends Parent {
    @Override
    void display() throws FileNotFoundException {   // narrower, valid
        System.out.println("Child display");
    }
}

public class Main {
    public static void main(String[] args) {
        Parent p = new Parent();
        Parent c = new Child();

        try {
            p.display();
            c.display();   // must still handle IOException, because the reference type is Parent
        } catch (IOException e) {
            System.out.println("Handled");
        }
    }
}
```

Output:

```
Parent display
Child display
```

**Key point:** `c.display()` is called through a `Parent` reference, so the compiler forces you to handle `IOException`, even though `Child` only declares `FileNotFoundException`.

If the reference type were `Child` instead:

java

```java
Child c = new Child();
c.display();   // only FileNotFoundException needs handling
```

#### Invalid example

java

```java
class Parent {
    void display() throws IOException { }
}

class Child extends Parent {
    @Override
    void display() throws Exception { }   // compile error: Exception is broader than IOException
}
```

Error message: _overridden method does not throw Exception_.

#### Related points

- **Constructors are not overridden**, so this rule doesn't apply. But a subclass constructor must declare (or the class must handle) any checked exception that the superclass constructor declares, because it calls `super()` implicitly.
- **Interface methods** follow the same rule. An implementing class cannot throw broader or new checked exceptions than the interface method declares.
- **`static` methods** are hidden, not overridden, and **`private` methods** aren't inherited, so this rule doesn't apply to either.
- **Overriding can remove `throws` entirely**, but the child cannot add one the parent didn't have (for checked exceptions).


#### Quick memory trick

Think of the parent's `throws` clause as a **promise to the caller**. The child can keep the promise, narrow it, or drop it, but it cannot break it.



- **Catching a checked exception that the `try` block can never throw is a compile error.** For example, `catch (IOException e)` around code that doesn't throw it fails to compile. `Exception` and `Throwable` are exempt.
- **Constructors and inheritance.** A subclass constructor must declare any checked exceptions the superclass constructor declares.
- **`throw` accepts any `Throwable` object.** `throw new X()` works, `throw null` gives a `NullPointerException`, and code after a `throw` is unreachable (compile error).
- **Multiple exceptions in `throws`:** `void f() throws IOException, SQLException` (comma-separated). Your table mentions it, but a one-line example would help.
- **Custom exceptions:** add a second constructor `(String message, Throwable cause)` for exception chaining, and mention `serialVersionUID`.
- **Rethrowing and wrapping:** catching a checked exception and throwing it as a `RuntimeException`. This is a very common real-world pattern.




#### Note


Suppose the parent class declares a checked exception:

```
class Parent {

    void display() throws IOException {
        System.out.println("Parent");
    }
}
```

The child class overrides it:

```
class Child extends Parent {

    @Override
    void display() throws IOException {
        System.out.println("Child");
    }
}
```

This is valid.

But the child cannot declare a broader checked exception:

```
class Child extends Parent {

    @Override
    void display() throws Exception { // Compilation error
        System.out.println("Child");
    }
}
```

Why?

Because code using a `Parent` reference should not suddenly be exposed to a broader checked exception merely because the runtime object is a `Child`.

Rules:

|Parent method|Overriding child method|
|---|---|
|No checked exception|Cannot introduce a new checked exception|
|`throws IOException`|Can declare `IOException`|
|`throws IOException`|Can declare a subclass of `IOException`|
|`throws IOException`|Cannot declare broader `Exception`|
|Any checked exception|Can omit the throws declaration|

Unchecked exceptions are not restricted by this checked-exception rule.





## Custom exceptions

Java provides many built-in exceptions, but sometimes your application needs its own exception types.

For example, imagine a banking application. Java doesn't provide a built-in `InsufficientBalanceException` specifically for your business rule.

We can create one.

### **A. Custom checked exception**

Extend `Exception`.

```
class InsufficientBalanceException extends Exception {

    public InsufficientBalanceException(String message) {
        super(message);
    }
}
```

Usage:

```
class BankAccount {

    int balance = 5000;

    void withdraw(int amount)
            throws InsufficientBalanceException {

        if (amount > balance) {
            throw new InsufficientBalanceException(
                "Insufficient balance"
            );
        }

        balance -= amount;
        System.out.println("Withdrawal successful");
    }
}
```

Main class:

```
public class Main {

    public static void main(String[] args) {

        BankAccount account = new BankAccount();

        try {
            account.withdraw(7000);
        }
        catch (InsufficientBalanceException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

Output:

```
Insufficient balance
```

Notice the relationship:

- `extends Exception` makes it a checked exception.
- `throws` declares that the method may propagate it.
- `throw` actually throws the exception.
- `super(message)` passes the message to the parent exception constructor.


### **B. Custom unchecked exception**

Extend `RuntimeException`.

```
class InvalidAgeException extends RuntimeException {

    public InvalidAgeException(String message) {
        super(message);
    }
}
```

Usage:

```
class User {

    void register(int age) {

        if (age < 18) {
            throw new InvalidAgeException("Age must be 18 or above");
        }

        System.out.println("Registration successful");
    }
}
```

You don't have to catch or declare `InvalidAgeException`.

### **Checked vs unchecked custom exceptions**

|Custom exception extends|Type|Handling required?|
|---|---|---|
|`Exception`|Checked|Catch or declare|
|`RuntimeException`|Unchecked|No|

**When should you use each?**

- Checked: When the caller is expected to handle a recoverable condition.

- Unchecked: When the problem represents invalid input, a violated precondition, or a programming/business-rule error that the caller isn't forced to catch.



## Try with Resources in java

#### 1.Resource

In Java, **resources** are external or system-managed objects that a program uses and must release after use.

Examples include:

- Files (`FileReader`, `FileInputStream`)
- Database connections (`Connection`)
- Database statements (`Statement`, `PreparedStatement`)
- Network connections (`Socket`)
- Streams (`InputStream`, `OutputStream`)


The important thing is that these resources consume system resources such as file handles, memory buffers, database connections, and network sockets.

A resource is an object that uses an external resource and needs to be closed after its work is complete.

For example, when you open a file using `FileReader`, Java opens a resource that should eventually be closed.

```
FileReader reader = new FileReader("data.txt");
```

After using it, you should close it:

```
reader.close();
```

**Why?** Because resources such as file handles, database connections, and sockets are limited. Leaving them open can cause resource leaks.

#### **2. How did we handle resources before try-with-resources?**

Before Java 7, developers commonly used `try-finally`.

Consider this example:

```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {

        FileReader reader = null;

        try {
            reader = new FileReader("data.txt");

            int data;

            while ((data = reader.read()) != -1) {
                System.out.print((char) data);
            }
        }
        finally {
            if (reader != null) {
                reader.close();
            }
        }
    }
```
##### **Understand the execution**

1. Initially, `reader` is `null`.
2. Inside `try`, we open the file.
3. We read its contents.
4. Whether the `try` block completes normally or an exception occurs, the `finally` block executes.
5. We close the reader if it was successfully initialized.

##### **But what was the problem?**

The code works, but it has some disadvantages:

- We need to declare the resource outside the `try` block.
- We need to check whether it is `null`.
- We must manually write the closing logic.
- With multiple resources, the code becomes more complicated.
- If both the main operation and `close()` throw exceptions, we must deal with both.

This made resource management unnecessarily verbose.

#### **3. Try-with-resources — introduced in Java 7**

Java 7 introduced **try-with-resources** to automatically close resources.

Instead of manually closing a resource in `finally`, Java closes it automatically.

Syntax:

```
try (ResourceType resource = new ResourceType()) {
    // Use resource
}
catch (Exception e) {
    // Handle exception
}
```

##### **Example**

```
import java.io.*;

public class Main {
    public static void main(String[] args) {

        try (FileReader reader = new FileReader("data.txt")) {

            int data;

            while ((data = reader.read()) != -1) {
                System.out.print((char) data);
            }

        }
        catch (IOException e) {
            System.out.println("File operation failed");
        }
    }
}
```

That's it!

We didn't write:

```
reader.close();
```

Java automatically closes the reader when execution leaves the try block.

Automatic resource management

#### 4. Working of Try-With-Resources

1. **Resource Initialization**
    
    - The `FileReader` object is created and opened.
    
2. **Try Block Executes**
    
    - Read or write operations are performed using the resource.
    
3. **Automatic Resource Closing**
    
    - Java automatically calls the `close()` method when the try block finishes.
        
    - This happens even if an exception occurs inside the try block.
    
4. **Exception Handling Continues**
    
    - After closing the resource, Java checks for a matching `catch` block.
    
    - If a matching `catch` block exists, it executes.


#### 5. **How does Java know which resources to close?**

A resource used in try-with-resources must implement either:

- `AutoCloseable`
    
- `Closeable` (which extends `AutoCloseable`)

Both `AutoCloseable` and `Closeable` are interfaces used for automatic resource management in Java.

For example:

```
public interface AutoCloseable {
    void close() throws Exception;
}
```

When Java encounters a resource in try-with-resources, it automatically invokes its `close()` method when the try block finishes.

You can even create your own resource.

```
class MyResource implements AutoCloseable {

    void doWork() {
        System.out.println("Working...");
    }

    @Override
    public void close() {
        System.out.println("Resource closed");
    }
}

public class Main {
    public static void main(String[] args) {

        try (MyResource resource = new MyResource()) {
            resource.doWork();
        }
    }
}
```

**Output:**

```
Working...
Resource closed
```

Notice that we never explicitly called `close()`.

**The relationship is:**

```
       AutoCloseable
             |
         Closeable
```

More precisely, `Closeable` **extends** `AutoCloseable`.

##### **1. AutoCloseable**

- Introduced in Java 7.
    
- Defines the `close()` method.
    
- Allows an object to be used in try-with-resources.
    

```
public interface AutoCloseable {
    void close() throws Exception;
}
```

##### **2. Closeable**

- Also used for resource management.
    
- Extends `AutoCloseable`.
    
- Its `close()` method throws `IOException`.


```
public interface Closeable extends AutoCloseable {
    void close() throws IOException;
}
```

##### **3. Which one does Java call?**

Java calls the resource object's `close()` **method**, not the interfaces themselves.

For example:

```
try (FileReader reader = new FileReader("data.txt")) {
    // Read file
}
```

`FileReader` implements `Closeable`, which extends `AutoCloseable`.

When the try block finishes, Java automatically invokes:

```
reader.close();
```

##### **Remember**

- `AutoCloseable` is the parent interface.
    
- `Closeable` is its child interface.
    
- Try-with-resources supports both.
    
- Java invokes the actual object's `close()` implementation automatically.


#### **6. What happens if an exception occurs?**

Consider:

```
class MyResource implements AutoCloseable {

    @Override
    public void close() {
        System.out.println("Resource closed");
    }
}

public class Main {
    public static void main(String[] args) {

        try (MyResource resource = new MyResource()) {

            System.out.println("Inside try");

            int result = 10 / 0;
        }
        catch (ArithmeticException e) {
            System.out.println("Exception handled");
        }
    }
}
```

**Output:**

```
Inside try
Resource closed
Exception handled
```

Even though an exception occurred, Java closed the resource before executing the catch block.

#### **7. Can we use multiple resources?**

Yes! You can declare multiple resources separated by semicolons.

```
import java.io.*;

public class Main {
    public static void main(String[] args) {

        try (
            FileReader reader = new FileReader("input.txt");
            FileWriter writer = new FileWriter("output.txt")
        ) {

            int data;

            while ((data = reader.read()) != -1) {
                writer.write(data);
            }

        }
        catch (IOException e) {
            System.out.println("File operation failed");
        }
    }
}
```

Both resources are automatically closed.

**Important:** Resources are closed in reverse order of initialization.

Here:

1. `FileReader` is initialized first.
    
2. `FileWriter` is initialized second.
    
3. `FileWriter` closes first.
    
4. `FileReader` closes second.

#### **8. What if both the try block and close() throw exceptions?**

This is a very important interview concept: **suppressed exceptions**.

Suppose:

- The try block throws `ArithmeticException`.
    
- The resource's `close()` method throws `IOException`.


Which exception takes priority?

The exception from the try block remains the primary exception. The exception from `close()` becomes a suppressed exception.

Java preserves both exceptions rather than simply losing one.

You can retrieve suppressed exceptions using:

```
e.getSuppressed();
```

This is one of the advantages of try-with-resources over a naive `try-finally` implementation.

#### **9. Before vs After — Comparison**

| Before Java 7                       | Try-with-resources                           |
| ----------------------------------- | -------------------------------------------- |
| Commonly used try-finally           | Uses try-with-resources                      |
| Manual `close()` call               | Automatic `close()` call                     |
| More boilerplate                    | Cleaner code                                 |
| Manual null checks may be needed    | No manual null check for declared resources  |
| More complicated exception handling | Supports suppressed exceptions automatically |

## Methods of exception class
When you catch an exception, you receive an **exception object** through the catch variable.

That object provides useful methods to retrieve information about the exception, understand where it occurred, and debug the problem.

### **1. Important methods of the Exception object**

|Method|Purpose|
|---|---|
|`getMessage()`|Returns the exception message.|
|`toString()`|Returns the exception class name and message.|
|`printStackTrace()`|Prints exception details and the stack trace.|
|`getCause()`|Returns the underlying cause, if present.|
|`getStackTrace()`|Returns an array of stack trace elements.|

### **2. Complete code example**

```
public class Main {
    public static void main(String[] args) {

        try {
            int result = 10 / 0;
        }
        catch (ArithmeticException e) {

            System.out.println("Message: " + e.getMessage());

            System.out.println("To String: " + e.toString());

            System.out.println("Stack Trace:");
            e.printStackTrace();

            System.out.println("Cause: " + e.getCause());

            System.out.println("Stack Trace Elements:");
            for (StackTraceElement element : e.getStackTrace()) {
                System.out.println(element);
            }
        }
    }
}
```


### **3. Output**

The output on standard error and standard output may appear in a different order because `printStackTrace()` writes to standard error (`System.err`).

Typical output:

```
Message: / by zero

To String: java.lang.ArithmeticException: / by zero

Stack Trace:
java.lang.ArithmeticException: / by zero
    at Main.main(Main.java:5)

Cause: null

Stack Trace Elements:
Main.main(Main.java:5)
```

_The line number depends on where the exception occurs in your source file._

### **4. Explanation of each method**

#### **A.** `getMessage()`

Returns only the exception message.

```
catch (ArithmeticException e) {
    System.out.println(e.getMessage());
}
```

Output:

```
/ by zero
```

#### **B.** `toString()`

Returns the exception class name along with its message.

```
catch (ArithmeticException e) {
    System.out.println(e.toString());
}
```

Output:

```
java.lang.ArithmeticException: / by zero
```

#### **C.** `printStackTrace()`

Prints the exception name, message, and the method-call path showing where the exception occurred.

```
catch (ArithmeticException e) {
    e.printStackTrace();
}
```

Output:

```
java.lang.ArithmeticException: / by zero
    at Main.main(Main.java:5)
```

**Why is it useful?**

It helps developers identify:

- Which exception occurred.
    
- What caused it.
    
- Where it occurred.
    
- Which methods were involved in the call sequence.
    

#### **D.** `getCause()`

Returns the underlying cause of an exception, if one was provided.

```
public class Main {
    public static void main(String[] args) {

        Exception original = new Exception("Database connection failed");

        Exception wrapper = new Exception("Application error", original);

        System.out.println(wrapper.getMessage());
        System.out.println(wrapper.getCause());
    }
}
```

Output:

```
Application error
java.lang.Exception: Database connection failed
```

Here, the database exception is the underlying cause of the application exception.

If no cause is provided, `getCause()` returns `null`.

#### **E.** `getStackTrace()`

Returns an array of `StackTraceElement` objects representing the stack trace.

```
public class Main {
    public static void main(String[] args) {

        try {
            int result = 10 / 0;
        }
        catch (ArithmeticException e) {

            StackTraceElement[] elements = e.getStackTrace();

            for (StackTraceElement element : elements) {
                System.out.println(element);
            }
        }
    }
}
```

Output:

```
Main.main(Main.java:5)
```

Unlike `printStackTrace()`, this method gives you the stack trace elements so you can inspect or process them programmatically.

#### **F. Quick revision**

| Method              | What you get                               |
| ------------------- | ------------------------------------------ |
| `getMessage()`      | `/ by zero`                                |
| `toString()`        | `java.lang.ArithmeticException: / by zero` |
| `printStackTrace()` | Full exception details and call path       |
| `getCause()`        | Underlying exception, or `null`            |
| `getStackTrace()`   | Array of stack trace elements              |

#### **G. Important interview point**

`printStackTrace()` is useful during development and debugging. However, in production applications, developers generally use logging frameworks such as SLF4J with Logback or Log4j instead of relying on `printStackTrace()`.

**Remember:** All these methods are inherited from Java's `Throwable` class, which is the parent class of both `Exception` and `Error`.


## Interview questions

### **A. Can we write try without catch?**

Yes, if you provide `finally`.

```
try {
    System.out.println("Try");
}
finally {
    System.out.println("Finally");
}
```

### **B. Can we write catch without try?**

No.

A catch block must be associated with a try block.

### **C. Can we write multiple catch blocks?**

Yes. Only the first matching catch block executes.

### **D. Can we write multiple finally blocks for one try?**

No. A try statement can have at most one finally block.

### **E. Can we throw an exception from finally?**

Yes.

```
try {
    System.out.println("Try");
}
finally {
    throw new RuntimeException("Error in finally");
}
```

The exception propagates to the caller.

Be careful: an exception thrown from `finally` can replace an exception already being propagated from `try` or `catch`.

### **F. Can we have nested try-catch?**

Yes.

```
try {
    try {
        int a = 10 / 0;
    }
    catch (ArithmeticException e) {
        System.out.println("Inner catch");
    }
}
catch (Exception e) {
    System.out.println("Outer catch");
}
```

Output:

```
Inner catch
```

The inner catch handles the exception, so it doesn't propagate to the outer catch.

### **G. Can we use** `throws` **with main()?**

Yes!

```
import java.io.*;

public class Main {

    public static void main(String[] args) throws IOException {

        FileReader file = new FileReader("data.txt");

    }
}
```

The JVM invokes `main()`. If a checked exception escapes from `main`, it remains uncaught and is reported by the JVM's uncaught-exception mechanism.

`throws IOException` does not handle the exception. It simply declares it.

### **H. What if an exception occurs inside a catch block?**

It is not handled by another catch block belonging to the same try statement.

```
try {
    int a = 10 / 0;
}
catch (ArithmeticException e) {

    int b = 10 / 0; // New exception
}
```

The second exception propagates outward unless another enclosing try-catch handles it.

### **I. Can we catch** `Throwable`**?**

Technically yes:

```
try {
    // Code
}
catch (Throwable t) {
    // Handle
}
```

But generally avoid catching `Throwable`, because it also catches `Error` subclasses, which usually should not be handled like normal application exceptions


