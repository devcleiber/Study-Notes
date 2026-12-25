<div align="center">

<h1>Java OOP</h1>

<p><strong>Object-oriented programming in Java.</strong></p>

<img src="https://img.shields.io/badge/Java%2021-18181f?style=for-the-badge&logo=openjdk&logoColor=fb7185" alt="Java 21"/>
<img src="https://img.shields.io/badge/OOP-9f1239?style=for-the-badge" alt="OOP"/>

<p><a href="../README.md">Repository home</a> · <a href="JavaCore-StudyNotes.md">Java Core</a></p>

</div>

<br/>

<h2 align="center">Contents</h2>

<p align="center">
<a href="#why-oop">Why OOP</a> · <a href="#classes-and-objects">Classes and objects</a> · <a href="#cohesion">Cohesion</a><br/>
<a href="#references">References</a> · <a href="#methods">Methods</a> · <a href="#encapsulation">Encapsulation</a><br/>
<a href="#overloading">Overloading</a> · <a href="#constructors">Constructors</a> · <a href="#initialization-blocks">Initialization blocks</a> · <a href="#static">static</a><br/>
<a href="#validation">Validation</a> · <a href="#associations">Associations</a> · <a href="#arraylist">ArrayList</a><br/>
<a href="#inheritance">Inheritance</a> · <a href="#final">final</a> · <a href="#enums">Enums</a> · <a href="#abstract-classes">Abstract classes</a><br/>
<a href="#interfaces">Interfaces</a> · <a href="#polymorphism">Polymorphism</a> · <a href="#glossary">Glossary</a>
</p>

<br/>

## Why OOP
 
In large programs, loose variables and functions are hard to understand and change. OOP groups **data** and **actions** into objects (Product, Student, Account). Writing `class` is not enough: the gain comes from dividing the program into clear responsibilities.
 
## Classes and objects
 
A **class** is the mold. An **object** is each unit created from it, with its own values. **Attributes** describe what it has; **methods**, what it does.
 
```java
public class Product {       // file: Product.java
    String name;             // attribute
    double price;
    int quantity;
}
```
 
### Creating objects
 
`new` creates the object and returns a **reference** to it. The dot accesses its members.
 
```java
Product p = new Product();   // p points to a new object
p.name = "Mouse";            // changes only this object
```
 
### Default values
 
Attributes start with a default: `null` for references, `0` / `0.0` for numbers, `false` for booleans. **Local variables** have no default and must receive a value before use.
 
```java
Product p = new Product();
System.out.println(p.name);     // null
System.out.println(p.price);    // 0.0
```
 
### main
 
Where the program starts. Objects are usually created and used there.
 
```java
public static void main(String[] args) {
    Product p = new Product();
}
```
 
## Cohesion
 
Each class should handle **one subject**, and each method one task. High cohesion makes code easier to change and reuse. Test: can you describe the class in one simple sentence? It does not mean creating tiny classes with no purpose.
 
```java
class Product  { String name; double price; }    // only product data
class Customer { String name; String email; }    // only customer data
```
 
## References
 
A primitive variable stores the **value**. An object variable stores a **reference** to the object. Copying a reference does not create another object.
 
```java
Product a = new Product();
Product b = a;                 // same object, two variables
b.name = "Keyboard";
System.out.println(a.name);    // Keyboard
```
 
### Same object vs same content
 
`==` asks whether both point to the **same object**. To compare content, use `equals()` (for your own classes, you need to override it).
 
```java
Product a = new Product();
Product c = new Product();
System.out.println(a == c);    // false: two objects
```
 
### null
 
`null` means the variable points to nothing. Accessing a member through it throws `NullPointerException`. Objects with no references are removed by the **garbage collector**.
 
```java
Product p = null;
if (p != null) {               // check before using
    System.out.println(p.name);
}
```
 
## Methods
 
A method gives behavior to the object and avoids repetition. `void` returns nothing.
 
```java
void show() {
    System.out.println(name);    // uses this object's data
}
```
 
### Parameters and arguments
 
The **parameter** is declared in the method; the **argument** is the value sent. Number, order and types must match.
 
```java
void addStock(int amount) {      // parameter
    quantity += amount;
}
 
p.addStock(5);                   // 5 is the argument
```
 
### return
 
Gives a result back and ends the method. Replace `void` with the returned type. Every path must return a value.
 
```java
double totalValue() {
    return price * quantity;
}
```
 
### Pass by value
 
Java **always** passes a copy. With a primitive, the copy is the value, so the original does not change.
 
```java
void doubleIt(int n) { n = n * 2; }    // changes only the copy
 
int x = 5;
doubleIt(x);                           // x is still 5
```
 
With an object, the copy is the **reference**. You can change the object, but reassigning the parameter does not affect the caller.
 
```java
void rename(Product p) {
    p.name = "Pen";        // visible outside
    p = new Product();     // changes only the local copy
}
```
 
### this
 
The current object. It separates an attribute from a parameter with the same name. It does not exist in `static` methods.
 
```java
void setName(String name) {
    this.name = name;      // attribute = parameter
}
```
 
### Varargs
 
Accepts zero or more arguments of one type, treated as an array. Only one per method, and it must be last.
 
```java
int sum(int... numbers) {
    int total = 0;
    for (int n : numbers) total += n;
    return total;
}
 
sum();  sum(1);  sum(1, 2, 3);
```
 
## Encapsulation
 
Protects the object's data: attributes are `private` and changes go through methods that apply rules.
 
```java
public class Account {
    private double balance;      // not accessible from outside
}
```
 
### Access modifiers
 
| Modifier | Visible to |
|---|---|
| `private` | the class itself |
| none (default) | same package |
| `protected` | same package and subclasses |
| `public` | everyone |
 
Start with `private` and open only what is needed.
 
### Getters and setters
 
A **getter** reads; a **setter** changes and should validate. Not every attribute needs a setter. For booleans the getter is usually `isActive()`.
 
```java
public double getPrice() {
    return price;
}
 
public void setPrice(double price) {
    if (price >= 0) {            // rejects negatives
        this.price = price;
    }
}
```
 
## Overloading
 
Same method name with **different parameters** (number, types or order of types). The compiler chooses by the arguments. Changing only the return type or parameter names is not overloading.
 
```java
int sum(int a, int b)          { return a + b; }
double sum(double a, double b) { return a + b; }   // other types
```
 
Java looks for the exact types first, then primitive promotion (`int` to `double`, `char` to `int`), then boxing (`int` to `Integer`), and varargs last.
 
## Constructors
 
Prepares the object at the moment of `new`. It has the class name and **no return type**, not even `void`.
 
```java
public Product(String name, double price) {
    this.name = name;
    this.price = price;
}
```
 
### Default constructor
 
Java creates an empty one only if you write **no** constructor. After writing any, declare the empty one yourself if you need it.
 
```java
public Product() { }
```
 
### this(...)
 
Calls another constructor of the same class. It goes on the first line.
 
```java
public Product(String name) {
    this(name, 0.0);       // reuses the two-parameter constructor
}
```
 
## Initialization blocks
 
Code directly inside the class. Rarely used, but it appears in real code.
 
- `{ }` runs on **every** `new`, before the constructor body.
- `static { }` runs **once**, when the class is initialized.
 
```java
static { System.out.println("class loaded"); }   // once
{        System.out.println("new object"); }     // each new
```
 
Order: static (once), then attributes and blocks top to bottom, then the constructor body.
 
## static
 
Belongs to the **class**, not to an object. A static attribute has a single copy shared by all objects.
 
```java
class Product {
    static int created = 0;      // one for the class
    Product() { created++; }
}
 
System.out.println(Product.created);   // access by class name
```
 
### Static methods
 
Called without an object. They have no `this`, so they cannot access instance attributes directly. `main` is static because it runs before any object exists.
 
```java
static int twice(int n) { return n * 2; }
 
Calculator.twice(4);     // 8
```
 
Do not make everything `static` to avoid `new`. Constants use `static final` and UPPERCASE names.
 
## Validation
 
An object should never be in an invalid state. Check **before** assigning, in setters, constructors and operations.
 
```java
public void setAge(int age) {
    if (age < 18) return;      // rejects and stops
    this.age = age;            // only valid values arrive here
}
```
 
### Strings
 
Check `null` first. `isEmpty()` detects `""`; `isBlank()` also detects only spaces. `||` short-circuits, so `isBlank()` is not called on `null`.
 
```java
if (name == null || name.isBlank()) return;
```
 
### Numbers and arrays
 
`< 0` accepts zero; `<= 0` rejects it. Avoid comparing `double` with `==`. For arrays, check `null` before `length` and check the index.
 
```java
if (index >= 0 && index < numbers.length) {
    System.out.println(numbers[index]);
}
```
 
### Constructors and operations
 
The constructor must not accept what the setter refuses, so reuse the rule. A business method checks whether the action can happen now.
 
```java
public void withdraw(double amount) {
    if (amount <= 0 || amount > balance) return;
    balance -= amount;
}
```
 
## Associations
 
One object keeps a reference to another: a **HAS-A** relationship.
 
```java
class School  { String name; }
class Student { School school; }   // a student has a school
```
 
The school must be assigned before use, or `student.school.name` throws `NullPointerException`.
 
### Cardinality
 
| Type | Meaning | Implementation |
|---|---|---|
| N:1 | many students, one school | each student holds one reference |
| 1:N | one school, many students | the school holds an array |
| N:N | students and subjects | arrays on both sides |
 
```java
class School {
    Student[] students = new Student[2];   // positions start as null
}
```
 
### Direction
 
**Unidirectional:** only one side knows the other. **Bidirectional:** both do, and you must fill both sides.
 
```java
student.school = school;          // student side
school.students[0] = student;     // school side
```
 
Cardinality answers "how many". Direction answers "who knows whom".
 
## ArrayList

An **ArrayList** is a resizable list from `java.util`. An array has a fixed length after creation. An `ArrayList` starts empty and grows as elements are added. It keeps insertion order, allows duplicates and uses indexes that start at zero.

`List<Student>` declares what the list holds. `new ArrayList<>()` creates the list. The angle brackets specify the element type. For primitive values, use wrapper types such as `Integer` for `int`.

### Common operations

| Method | What it does |
|---|---|
| `add(value)` | Appends an element |
| `get(index)` | Reads an element |
| `set(index, value)` | Replaces an existing element |
| `remove(index)` | Removes an element and shifts the following elements left |
| `remove(value)` | Removes the first matching element, if present |
| `size()` | Returns the number of elements |
| `isEmpty()` | Checks whether the list is empty |

Use indexes from `0` to `size() - 1` with `get`, `set` and `remove(index)`. An index outside that range throws `IndexOutOfBoundsException`. In a `List<Integer>`, `remove(1)` removes the element at index 1. Use `remove(Integer.valueOf(1))` to remove the value 1.

### One school, many students

The school can keep its students in a list when the number of students is unknown in advance.

```java
import java.util.ArrayList;
import java.util.List;

class SchoolExample {
    public static void main(String[] args) {
        School school = new School();
        school.students.add(new Student("Ana"));
        school.students.add(new Student("Bruno"));

        System.out.println(school.students.size());       // 2
        System.out.println(school.students.get(0).name);  // Ana

        for (Student student : school.students) {
            System.out.println(student.name);
        }
    }
}

class Student {
    String name;

    Student(String name) {
        this.name = name;
    }
}

class School {
    List<Student> students = new ArrayList<>();
}
```

The list holds references to the `Student` objects. Each call to `add` adds one student to the school.

## Inheritance
 
A subclass reuses and specializes a superclass: an **IS-A** relationship, declared with `extends`. A class extends only one class, and every class descends from `Object`. Do not inherit just to reuse code.
 
```java
class Person { String name; }
class Employee extends Person { String role; }   // an employee IS A person
```
 
### protected
 
Subclasses access `protected` members directly. `private` ones only through public methods.
 
```java
class Person { protected String name; }
```
 
### super and constructors
 
Constructors are not inherited. `super(...)` calls the superclass constructor and goes first. `this(...)` and `super(...)` cannot be used together.
 
```java
Employee(String name) {
    super(name);        // builds the Person part first
}
```
 
The superclass is always built before the subclass: parent, then child.
 
### Overriding
 
The subclass redefines an inherited method with the same signature. `@Override` makes the compiler check it. `super.method()` runs the parent version.
 
```java
@Override
void introduce() {
    super.introduce();                  // keeps the parent behavior
    System.out.println("I work here");  // adds more
}
```
 
Rules: same parameters, compatible return, visibility equal or greater. `private`, `static` and `final` methods are not overridden.
 
### toString()
 
Inherited from `Object`. `println(obj)` calls it. The default shows something like `Student@1b6d3586`, so override it.
 
```java
@Override
public String toString() {
    return "Student{name=" + name + "}";
}
```
 
## final
 
| Where | Effect |
|---|---|
| variable / attribute | assigned only once |
| method | cannot be overridden |
| class | cannot be extended (`String` is one) |
 
```java
final Circle c = new Circle();
c.radius = 3;            // allowed: the object can change
// c = new Circle();     // error: the reference cannot
```
 
## Enums
 
A closed list of allowed values. With a `String`, a typo like `"AVAILBLE"` compiles; with an enum it does not. Use it for fixed values such as status or days.
 
```java
public enum Status { AVAILABLE, LOW_STOCK, OUT_OF_STOCK }
 
Status status = Status.LOW_STOCK;
if (status == Status.LOW_STOCK) {        // == is fine for enums
    System.out.println("Restock");
}
```
 
### Attributes and constructor
 
An enum is a class: each constant is an object. The constructor cannot be public, and a `;` is required after the constants.
 
```java
public enum Status {
    AVAILABLE(1), LOW_STOCK(2);             // each calls the constructor
 
    private final int code;
    Status(int code) { this.code = code; }
    public int getCode() { return code; }
}
```
 
### Behavior per constant
 
The enum declares an abstract method and each constant implements it.
 
```java
enum Operation {
    SUM {
        @Override int apply(int a, int b) { return a + b; }
    };
 
    abstract int apply(int a, int b);
}
```
 
### Built-in methods
 
| Method | Returns |
|---|---|
| `values()` | all constants |
| `valueOf("NAME")` | constant by exact name, or `IllegalArgumentException` |
| `name()` | the constant's name |
| `ordinal()` | position from 0 (do not use it as a stored ID) |
 
To search by an attribute, write your own method inside the enum:
 
```java
static Status findByCode(int code) {
    for (Status s : values()) {
        if (s.getCode() == code) return s;
    }
    return null;                             // caller must handle it
}
```
 
## Abstract classes
 
An incomplete mold for a general concept (Shape, Employee). It **cannot** be instantiated, only extended.
 
```java
abstract class Shape {
    String name;                        // common state
    abstract double area();             // no body: subclasses decide
}
 
class Circle extends Shape {
    double radius;
    @Override
    double area() { return Math.PI * radius * radius; }
}
```
 
Rules:
 
- It can have attributes, constructors (called with `super`), concrete and static methods, and zero or more abstract methods.
- A class with an abstract method must be abstract.
- A concrete subclass implements all abstract methods; an abstract subclass may postpone them.
- An abstract method cannot be `private`, `final` or `static`, and a class cannot be both `abstract` and `final`.
 
## Interfaces
 
A contract of **what a class can do**. Unrelated classes (Bird, Plane) can share it.
 
```java
interface Flyer {
    void fly();                 // implicitly public abstract
}
 
class Bird implements Flyer {
    @Override
    public void fly() {         // must be public
        System.out.println("Flapping wings");
    }
}
```
 
A class can implement several interfaces, with `extends` written before `implements`. An interface can extend several interfaces.
 
```java
class Duck extends Animal implements Flyer, Swimmer { }  // must implement both
```
 
### Constants
 
Attributes are automatically `public static final`.
 
```java
interface Config { int MAX_TRIES = 3; }
```
 
### default, static and private methods
 
| Method | Purpose |
|---|---|
| `default` (Java 8) | has a body; classes inherit it and may override |
| `static` (Java 8) | called by the interface name |
| `private` (Java 9) | shared code inside the interface |
 
```java
default void takeOff() { System.out.println("Taking off"); }
```
 
If two interfaces bring the same `default`, the class must override it and may choose with `A.super.method()`.
 
### Interface or abstract class?
 
| | Abstract class | Interface |
|---|---|---|
| Idea | IS A | CAN DO |
| Quantity | one (`extends`) | many (`implements`) |
| State and constructor | yes | no |
 
Common interfaces: `List`, `Comparable`, `Runnable`.
 
## Polymorphism
 
The same method name with different behaviors.
 
### Upcasting and dynamic binding
 
A variable of the parent type can hold a child object. The compiler checks the **variable** type; at runtime Java runs the method of the **real object**.
 
```java
class Animal { void sound() { System.out.println("..."); } }
class Dog extends Animal {
    @Override void sound() { System.out.println("Woof"); }
}
 
Animal a = new Dog();
a.sound();                 // Woof
```
 
It works with arrays too, so new subclasses do not change the loop. The same applies to abstract classes and interfaces as types.
 
```java
for (Animal animal : animals) {
    animal.sound();        // each answers its own way
}
```
 
### instanceof and downcasting
 
Through a parent variable you only see parent members. Check the type before casting, or risk `ClassCastException`.
 
```java
if (a instanceof Dog dog) {    // Java 16+
    dog.fetch();               // Dog-only method
}
```
 
### What is not polymorphic
 
Attributes and `static` or `private` methods are not overridden. For attributes, the variable type decides.
 
### Override vs overload
 
| | Override | Overload |
|---|---|---|
| Parameters | same | different |
| Where | subclass | same class or inherited |
| Decided | runtime, by the object | compile time, by argument types |
 
```java
void print(Animal a) { }    // version 1
void print(Dog d)    { }    // version 2
 
Animal a = new Dog();
print(a);                   // version 1: the variable type decides
```
 
## Glossary
 
| Term | Meaning |
|---|---|
| class / object | mold / instance created with `new` |
| attribute / method | data / action |
| reference | link to an object; `null` is no link |
| cohesion | one clear purpose |
| encapsulation | controlled access |
| constructor | prepares the object |
| getter / setter | reads / changes |
 