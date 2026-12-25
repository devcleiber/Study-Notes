<div align="center">

<h1>Java Core</h1>

<p><strong>Fundamentals of the Java language (Java 21).</strong></p>

<img src="https://img.shields.io/badge/Java%2021-18181f?style=for-the-badge&logo=openjdk&logoColor=fb7185" alt="Java 21"/>
<img src="https://img.shields.io/badge/Core-9f1239?style=for-the-badge" alt="Core"/>

<p><a href="../README.md">Repository home</a> · <a href="JavaOop-Studynotes.md">Java OOP</a></p>

</div>

<br/>

<h2 align="center">Contents</h2>

<p align="center">
<a href="#first-program">First program</a> · <a href="#variables-and-types">Variables and types</a> · <a href="#operators">Operators</a><br/>
<a href="#math">Math</a> · <a href="#scanner">Scanner</a> · <a href="#conditionals">Conditionals</a> · <a href="#switch">switch</a><br/>
<a href="#loops">Loops</a> · <a href="#arrays">Arrays</a> · <a href="#review">Review</a>
</p>

<br/>

## First program

Java code lives inside a **class**. A **method** is a block that performs a task, and an **instruction** is one action inside it. The program starts at the `main` method.

```java
public class Main {                              // class named Main (file: Main.java)
    public static void main(String[] args) {     // where execution starts
        System.out.println("Hello, world!");     // prints and breaks the line
    }
}
```

`{ }` delimit blocks and `;` ends an instruction.

### Parts of the main method

| Part            | Meaning                                      |
| --------------- | -------------------------------------------- |
| `public`        | accessible from anywhere                     |
| `static`        | runs without creating an object of the class |
| `void`          | returns no value                             |
| `main`          | name of the entry method                     |
| `String[] args` | texts received as arguments                  |

### print and println

`println` breaks the line after printing; `print` does not.

```java
System.out.print("Hello ");     // stays on the same line
System.out.println("Java");     // Hello Java
```

## Variables and types

A **variable** is a named space that stores a value. To **declare** is to give it a type and a name. To **initialize** is to give it the first value. `=` assigns a value.

```java
int age;            // declaration
age = 18;           // initialization
int year = 2026;    // both at once
```

### Primitive types

The type tells Java what the data is, and the compiler rejects incompatible operations.

| Type      | What it stores                | Example                       |
| --------- | ----------------------------- | ----------------------------- |
| `byte`    | very small integer            | `byte age = 18;`              |
| `short`   | small integer                 | `short year = 2026;`          |
| `int`     | integer, the usual choice     | `int quantity = 10;`          |
| `long`    | large integer (ends with `L`) | `long population = 1000000L;` |
| `float`   | decimal (ends with `f`)       | `float height = 1.75f;`       |
| `double`  | decimal with more precision   | `double salary = 2500.50;`    |
| `char`    | one character, single quotes  | `char letter = 'A';`          |
| `boolean` | `true` or `false`             | `boolean active = true;`      |

For exact money calculations, use the `BigDecimal` class instead of `double`.

### String

Stores text, in double quotes. It is a **class**, not a primitive.

```java
String name = "Cleiber";    // text
char initial = 'C';         // a single character
```

## Operators

### Arithmetic

| Operator        | Meaning                         |
| --------------- | ------------------------------- |
| `+` `-` `*` `/` | add, subtract, multiply, divide |
| `%`             | remainder of a division         |

```java
int rest = 10 % 3;    // 1
```

### Relational

Compare two values. The result is always `true` or `false`.

| Operator  | Meaning                         |
| --------- | ------------------------------- |
| `==` `!=` | equal, different                |
| `>` `<`   | greater, less                   |
| `>=` `<=` | greater or equal, less or equal |

```java
int age = 18;
boolean adult = age >= 18;    // true
```

`=` assigns. `==` compares.

### Comparing Strings: equals()

A `String` is an object. `==` checks whether both are the **same object**, while `equals()` compares the **content**.

```java
String name = "Cleiber";
name.equals("Cleiber");              // true, same content
name.equalsIgnoreCase("CLEIBER");    // true, ignores upper/lower case
```

Primitives: `==`. String content: `equals()`.

### Logical

Combine or invert conditions.

| Operator                  | Reading | True when            |
| ------------------------- | ------- | -------------------- |
| `&&`                      | and     | both are true        |
| <code>&#124;&#124;</code> | or      | at least one is true |
| `!`                       | not     | the value is false   |

```java
boolean canDrive = age >= 18 && hasLicense;    // needs both
boolean canPay = hasPix || hasCash;            // one is enough
boolean noLicense = !hasLicense;               // inverts
```

### Compound assignment and ++ / --

Short ways to update a variable.

```java
int i = 0;
i++;       // 1  (adds 1)
i--;       // 0  (subtracts 1)
i += 5;    // 5  (same as i = i + 5)
```

### Ternary operator

An `if/else` that produces a value: `condition ? if_true : if_false`. Use it for simple decisions only.

```java
String result = age >= 18 ? "Adult" : "Minor";
```

## Math

### Integer and decimal division

The result depends on the types. `int / int` gives an `int` and drops the decimals. Use at least one `double` to keep them.

```java
int a = 10 / 3;          // 3
double b = 10.0 / 3;     // 3.333...
```

### Even and odd

A number is even when the remainder of dividing it by 2 is zero.

```java
boolean even = number % 2 == 0;
```

### Math class

Ready-made mathematical methods. No import needed.

| Method           | Result              |
| ---------------- | ------------------- |
| `Math.abs(x)`    | absolute value      |
| `Math.pow(x, y)` | x to the power of y |
| `Math.sqrt(x)`   | square root         |
| `Math.round(x)`  | nearest integer     |
| `Math.ceil(x)`   | rounds up           |
| `Math.floor(x)`  | rounds down         |
| `Math.max(a, b)` | larger value        |
| `Math.min(a, b)` | smaller value       |

```java
double power = Math.pow(2, 3);    // 8.0
int bigger = Math.max(4, 9);      // 9
```

## Scanner

A class that reads input, usually from the keyboard (`System.in`). `import` tells Java where to find it, and goes at the top of the file.

```java
import java.util.Scanner;

Scanner scanner = new Scanner(System.in);    // creates the reader
```

### Reading values

| Method          | Reads        |
| --------------- | ------------ |
| `nextInt()`     | `int`        |
| `nextDouble()`  | `double`     |
| `nextBoolean()` | `boolean`    |
| `next()`        | one word     |
| `nextLine()`    | a whole line |

`nextDouble()` follows the computer's language settings: on a pt-BR system it usually expects `2,5` instead of `2.5`.

```java
System.out.print("Name: ");
String name = scanner.nextLine();    // waits for the user to type
System.out.println("Hi, " + name);   // + joins texts
scanner.close();                     // only when you finish reading
```

### The nextLine() trap

`nextInt()` reads the number but leaves the Enter in the input. The next `nextLine()` reads that leftover and returns an empty text. Consume it first.

```java
int age = scanner.nextInt();
scanner.nextLine();                  // consumes the Enter
String city = scanner.nextLine();    // now reads correctly
```

## Conditionals

### if and else

`if` runs a block when the condition is `true`. `else` is the alternative path.

```java
if (age >= 18) {
    System.out.println("Adult");
} else {
    System.out.println("Minor");
}
```

### else if

Java tests from top to bottom. The first true condition runs and the rest are skipped. `else` covers what is left.

```java
if (grade >= 9) {
    System.out.println("Excellent");
} else if (grade >= 6) {
    System.out.println("Approved");
} else {
    System.out.println("Failed");
}
```

### Boolean conditions

A `boolean` is already a condition, so `== true` is unnecessary.

```java
if (!hasLicense) {    // "if does not have a license"
    System.out.println("Cannot drive");
}
```

### Nested if

Use it when the second decision depends on the first.

```java
if (age >= 18) {
    if (hasLicense) {
        System.out.println("Can drive");
    }
}
```

## switch

Chooses a path based on a specific value. Each `case` is a possible value, `break` leaves the switch and `default` runs when nothing matches.

```java
switch (option) {
    case 1:
        System.out.println("Register");
        break;                              // stops here
    case 2:
        System.out.println("Search");
        break;
    default:
        System.out.println("Invalid");      // no case matched
}
```

Without `break`, execution continues into the next cases.

### Arrow syntax (Java 14+)

Extra, not in the original guide. It needs no `break`.

```java
switch (option) {
    case 1 -> System.out.println("Register");
    case 2 -> System.out.println("Search");
    default -> System.out.println("Invalid");
}
```

### switch or if/else?

| Situation                                  | Prefer    |
| ------------------------------------------ | --------- |
| specific options, numbered menus           | `switch`  |
| ranges (`grade >= 6`), combined conditions | `if/else` |

## Loops

Repeat a block of code.

| Loop       | Use when                                          |
| ---------- | ------------------------------------------------- |
| `while`    | repetition depends on a condition that may change |
| `for`      | there is a counter or a known quantity            |
| `do while` | the block must run at least once                  |

### while

Tests **before** running, so it may never run.

```java
int i = 0;
while (i < 3) {
    System.out.println(i);    // 0, 1, 2
    i++;                      // without this, it never ends
}
```

### do while

Runs first and tests **after**.

```java
int option;
do {
    option = scanner.nextInt();    // asks at least once
} while (option != 0);             // repeats until 0
```

### for

Puts the counter control in one line: **start**; **condition**; **update**.

```java
for (int i = 0; i < 3; i++) {
    System.out.println(i);    // 0, 1, 2
}
```

### break and continue

`break` ends the loop immediately. `continue` jumps to the next iteration.

```java
for (int i = 0; i < 10; i++) {
    if (i == 1) continue;     // skips 1
    if (i == 3) break;        // stops at 3
    System.out.println(i);    // 0, 2
}
```

### Nested loops

A loop inside another. For each turn of the outer one, the inner one runs completely. Usually outer = rows, inner = columns.

```java
for (int row = 0; row < 2; row++) {
    for (int col = 0; col < 3; col++) {
        System.out.print("*");
    }
    System.out.println();    // ends the row
}
```

## Arrays

Several values of the **same type** under one name. Each position has an **index**, starting at 0. The size is fixed after creation.

```java
int[] numbers = {10, 20, 30};
int first = numbers[0];    // 10
int last = numbers[2];     // 30
```

Accessing an index that does not exist throws `ArrayIndexOutOfBoundsException`.

### new and length

`new` creates the space; then you fill it by index. Empty `int` positions hold 0. `length` is the number of positions.

```java
int[] scores = new int[5];    // indexes 0 to 4
scores[0] = 10;
int size = scores.length;     // 5
```

### Traversing

Use a `for` from 0 while the index is less than `length`.

```java
for (int i = 0; i < scores.length; i++) {
    System.out.println(scores[i]);
}
```

To fill it from the keyboard, assign inside the loop: `scores[i] = scanner.nextInt();`

### Matrix

A two-dimensional array: rows and columns. Access the row first, then the column.

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6}
};
int value = matrix[0][1];        // 2 (row 0, column 1)
int[][] empty = new int[3][3];   // 3 rows, 3 columns
```

### Traversing a matrix

The outer loop controls the row and the inner one the column.

```java
for (int r = 0; r < matrix.length; r++) {            // rows
    for (int c = 0; c < matrix[r].length; c++) {     // columns of this row
        System.out.println(matrix[r][c]);
    }
}
```

| Structure | Organization     | Access                |
| --------- | ---------------- | --------------------- |
| Vector    | sequence         | `vector[index]`       |
| Matrix    | rows and columns | `matrix[row][column]` |

## Review

| Need                 | Use                                |
| -------------------- | ---------------------------------- |
| store a value        | variable                           |
| calculate or compare | operators (`equals()` for Strings) |
| receive input        | `Scanner`                          |
| decide               | `if/else`, `switch`                |
| repeat               | `while`, `do while`, `for`         |
| keep several values  | array                              |

Most examples are snippets: put them inside `main` and declare the variables they use.
