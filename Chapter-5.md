# WEEK 5 - CH 5 - DRAFT
# Chapter 5: Data Types and Memory Management in Java

## Learning Objectives
By the end of this chapter, you will be able to:
*	Identify and correctly use Java primitive and reference data types
*	Explain the differences between Java and Python typing systems
*	Perform type casting (implicit and explicit) safely and effectively
*	Use arrays and ArrayLists for storing and processing data
*	Understand when to use ArrayLists vs. HashMaps for different programming tasks
*	Apply Java documentation to learn independently about data structures

## Chapter Overview
This chapter introduces you to Java's type system, one of the most fundamental aspects of the language. Unlike dynamically typed languages such as Python, Java requires explicit type declarations for all variables. We'll explore the distinction between primitive types (which store simple values directly) and reference types (which store objects), learn how to convert between types, and master the essential data structures that form the backbone of Java programming.

## Prerequisites Review
Before proceeding, ensure you understand:
*	Basic variable declaration and assignment
*	Method calls and dot notation
*	Control structures (loops and conditionals)
*	The concept of objects vs. primitive values

## Other Interactive Resources
[Data Types](https://www.w3schools.com/java/java_data_types.asp)
[Casting](https://www.w3schools.com/java/java_type_casting.asp)
[Operators](https://www.w3schools.com/java/java_operators.asp)
[Strings](https://www.w3schools.com/java/java_strings.asp)
[Arrays](https://www.w3schools.com/java/java_arrays.asp)
[Type Casting](https://www.w3schools.com/programming/prog_type_casting.php)
[Array List](https://www.w3schools.com/java/java_howto_loop_through_arraylist.asp)
[Hash Map](https://www.w3schools.com/java/java_howto_loop_through_hashmap.asp)

## Conceptual Foundation
### Core Concepts Introduction
Java's type system serves as both a safety net and a performance optimization tool. Every variable in Java must be declared with a specific type, and the compiler checks that operations performed on variables are appropriate for their types. This strong typing prevents many runtime errors that plague dynamically typed languages.

The Java type system divides all data into two fundamental categories:
1.	Primitive Types: These represent simple values like numbers, characters, and boolean values. They are stored directly in memory and are not objects.
2.	Reference Types: These represent objects, including strings, arrays, and user-defined classes. They store references (memory addresses) to objects rather than the objects themselves.

### Theoretical Background
Understanding Java's type system requires grasping how memory works in Java programs. When you declare a primitive variable, Java allocates memory to store the actual value. When you declare a reference variable, Java allocates memory to store a reference to an object located elsewhere in memory.
This distinction has profound implications for how variables behave when assigned, compared, and passed to methods. Consider these two declarations:

```
int x = 5;           // Primitive: stores the value 5 directly
String s = "Hello";  // Reference: stores a reference to a String object
```

The variable x contains the actual number 5, while s contains a reference to a String object containing "Hello".

### Why This Matters (Real-world Context)
Professional Java applications manage vast amounts of data efficiently through careful type selection. A banking system might use primitive double values for account balances (for performance) but reference types like ArrayList<Transaction> for transaction histories (for flexibility). Understanding these trade-offs enables you to write programs that are both correct and efficient.

### Syntax and Mechanics
### Formal Syntax Reference

Primitive Type Declarations

```
// Integer types
byte smallNumber = 127;        // -128 to 127
short mediumNumber = 32767;    // -32,768 to 32,767
int standardNumber = 2147483647; // -2^31 to 2^31-1
long largeNumber = 9223372036854775807L; // -2^63 to 2^63-1

// Floating-point types
float precision = 3.14f;       // Single precision
double doublePrecision = 3.141592653589793; // Double precision

// Character and boolean
char letter = 'A';             // Single Unicode character
boolean isTrue = true;         // true or false only
```

### Reference Type Declarations
```
// Strings
String name = "Alice";
String greeting = new String("Hello");

// Arrays
int[] numbers = {1, 2, 3, 4, 5};
String[] names = new String[10];

// Collections
ArrayList<String> dynamicList = new ArrayList<>();
HashMap<String, Integer> keyValuePairs = new HashMap<>();
Type Casting Syntax

// Implicit casting (automatic, safe)
int wholeNumber = 42;
double decimal = wholeNumber; // int automatically becomes double

// Explicit casting (manual, potentially unsafe)
double pi = 3.14159;
int truncated = (int) pi; // Explicit cast required, loses decimal part
```

## Step-by-Step Explanations
### Understanding Primitive Types

Java provides eight primitive types, each designed for specific use cases:

Integer Types: byte, short, int, and long represent whole numbers with different ranges. Use int for most purposes unless you need to save memory (byte, short) or handle very large numbers (long).

Floating-Point Types: float and double represent decimal numbers. Use double for most decimal calculations as it provides better precision.

Character Type: char represents a single Unicode character. Despite storing characters, it's actually a 16-bit integer type.

Boolean Type: boolean can only be true or false. Unlike some languages, Java booleans cannot be converted to numbers.
Understanding Reference Types

### Reference types encompass all objects in Java, including:

Strings: Although they appear simple, strings are actually objects. This explains why string comparison requires the .equals() method rather than ==.

Arrays: Fixed-size collections of elements. Once created, their size cannot be changed.

Collections: Dynamic data structures like ArrayList and HashMap that can grow and shrink during program execution.

### Type Casting Mechanics
Java performs implicit casting automatically when converting from a smaller type to a larger type (e.g., int to double). This is safe because no data is lost.

Explicit casting is required when converting from a larger type to a smaller type or between incompatible types. This may result in data loss and requires careful consideration.

### Syntax Variations
Array Initialization Variations
```
// Declaration and initialization together
int[] numbers1 = {1, 2, 3, 4, 5};

// Declaration, then initialization
int[] numbers2 = new int[5];
numbers2[0] = 1;
numbers2[1] = 2;
// ... and so on

// Alternative array declaration syntax
int numbers3[] = new int[5]; // Less preferred but valid
Generic Type Syntax
// Full generic specification
ArrayList<String> list1 = new ArrayList<String>();

// Diamond operator (Java 7+)
ArrayList<String> list2 = new ArrayList<>();

// Raw types (discouraged, but valid)
ArrayList list3 = new ArrayList(); // Generates warnings
```

## Guided Examples
### Simple Example: Basic Type Usage
Let's create a simple program that demonstrates primitive and reference types:

```
public class TypeDemo {
    public static void main(String[] args) {
        // Primitive types
        int age = 25;
        double height = 5.9;
        char grade = 'A';
        boolean isStudent = true;
        
        // Reference types
        String name = "John Doe";
        
        // Display information
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Height: " + height + " feet");
        System.out.println("Grade: " + grade);
        System.out.println("Is student: " + isStudent);
        
        // Demonstrate string vs primitive comparison
        String str1 = "Hello";
        String str2 = "Hello";
        String str3 = new String("Hello");
        
        System.out.println("str1 == str2: " + (str1 == str2));         // true
        System.out.println("str1 == str3: " + (str1 == str3));         // false
        System.out.println("str1.equals(str3): " + str1.equals(str3)); // true
    }
}
```

This example illustrates the fundamental difference between primitive and reference types. Notice how string comparison works differently depending on whether you use == or .equals().

### Intermediate Example: Working with Arrays and Collections

```
import java.util.ArrayList;
import java.util.HashMap;

public class DataStructureDemo {
    public static void main(String[] args) {
        // Array example - fixed size
        int[] testScores = {85, 92, 78, 96, 88};
        
        System.out.println("Test Scores:");
        for (int i = 0; i < testScores.length; i++) {
            System.out.println("Test " + (i + 1) + ": " + testScores[i]);
        }
        
        // Calculate average
        int sum = 0;
        for (int score : testScores) {
            sum += score;
        }
        double average = (double) sum / testScores.length;
        System.out.println("Average: " + average);
        
        // ArrayList example - dynamic size
        ArrayList<String> groceryList = new ArrayList<>();
        groceryList.add("Milk");
        groceryList.add("Bread");
        groceryList.add("Eggs");
        
        System.out.println("\nGrocery List:");
        for (String item : groceryList) {
            System.out.println("- " + item);
        }
        
        // HashMap example - key-value pairs
        HashMap<String, Double> prices = new HashMap<>();
        prices.put("Milk", 3.49);
        prices.put("Bread", 2.99);
        prices.put("Eggs", 4.29);
        
        System.out.println("\nPrices:");
        for (String item : groceryList) {
            System.out.println(item + ": $" + prices.get(item));
        }
        
        // Calculate total cost
        double totalCost = 0;
        for (double price : prices.values()) {
            totalCost += price;
        }
        System.out.println("Total cost: $" + totalCost);
    }
}
```

This example demonstrates practical usage of arrays, ArrayLists, and HashMaps, showing how each data structure serves different purposes in real applications.

### Advanced Example: Type Casting and Data Processing

```
import java.util.ArrayList;
import java.util.List;

public class AdvancedTypeDemo {
    public static void main(String[] args) {
        // Simulating transaction data
        List<String[]> transactions = new ArrayList<>();
        transactions.add(new String[]{"Purchase", "50.75", "2025-01-16"});
        transactions.add(new String[]{"Sale", "100.00", "2025-01-16"});
        transactions.add(new String[]{"Purchase", "25.50", "2025-01-17"});
        transactions.add(new String[]{"Refund", "15.25", "2025-01-17"});
        
        // Process transactions using streams and type casting
        double totalPurchases = transactions.stream()
            .filter(t -> t[0].equalsIgnoreCase("Purchase"))
            .mapToDouble(t -> Double.parseDouble(t[1]))
            .sum();
            
        double totalSales = transactions.stream()
            .filter(t -> t[0].equalsIgnoreCase("Sale"))
            .mapToDouble(t -> Double.parseDouble(t[1]))
            .sum();
            
        System.out.println("Total Purchases: $" + totalPurchases);
        System.out.println("Total Sales: $" + totalSales);
        System.out.println("Net Income: $" + (totalSales - totalPurchases));
        
        // Demonstrate type casting scenarios
        demonstrateTypeCasting();
    }
    
    private static void demonstrateTypeCasting() {
        System.out.println("\n=== Type Casting Examples ===");
        
        // Implicit casting (widening)
        int intValue = 42;
        double doubleValue = intValue;
        System.out.println("Implicit: int " + intValue + " -> double " + doubleValue);
        
        // Explicit casting (narrowing)
        double pi = 3.14159;
        int truncatedPi = (int) pi;
        System.out.println("Explicit: double " + pi + " -> int " + truncatedPi);
        
        // Casting with potential data loss
        long bigNumber = 1000000000L;
        int smallerNumber = (int) bigNumber;
        System.out.println("Long " + bigNumber + " -> int " + smallerNumber);
        
        // String to number conversion
        String numberString = "123";
        int parsedNumber = Integer.parseInt(numberString);
        System.out.println("String \"" + numberString + "\" -> int " + parsedNumber);
        
        // Character to number conversion
        char digit = '7';
        int numericValue = Character.getNumericValue(digit);
        System.out.println("char '" + digit + "' -> int " + numericValue);
    }
}
```

This advanced example integrates multiple concepts: collections, streams, type casting, and data processing. It demonstrates how these features work together in realistic scenarios.

### Common Pitfalls and Debugging

Typical Mistakes

1. String Comparison with ==
Problem: Using == to compare strings instead of .equals()

```
String input = getUserInput(); // Returns "hello"
if (input == "hello") { // Wrong! May not work as expected
    System.out.println("Greeting detected");
}
```

Solution: Use .equals() for content comparison

```
String input = getUserInput();
if (input.equals("hello")) { // Correct!
    System.out.println("Greeting detected");
}
```

2. Forgetting to Initialize Variables
Problem: Declaring variables without initializing them

```
int count;
System.out.println(count); // Compilation error!
Solution: Always initialize variables before use
int count = 0;
System.out.println(count); // Works correctly
```

3. Array Index Out of Bounds
Problem: Accessing array elements beyond the array's size

```
int[] numbers = {1, 2, 3};
System.out.println(numbers[3]); // Runtime error!
Solution: Always check array bounds
int[] numbers = {1, 2, 3};
if (numbers.length > 3) {
    System.out.println(numbers[3]);
} else {
    System.out.println("Index out of bounds");
}
```

4. Type Casting Data Loss
Problem: Losing data during explicit casting

```
double price = 19.99;
int dollars = (int) price; // dollars = 19, cents lost!
Solution: Consider rounding or using appropriate data types
double price = 19.99;
int dollars = (int) Math.round(price); // dollars = 20
```

## Error Messages and Solutions

```
"Cannot find symbol"
```

This usually indicates a typo in variable names or using undeclared variables.

```
int age = 25;
System.out.println(Age); // Error: 'Age' vs 'age'
"Incompatible types"
This occurs when trying to assign incompatible types without proper casting.
int number = 3.14; // Error: cannot assign double to int
int number = (int) 3.14; // Solution: explicit cast
```

```
"NullPointerException"
```

This runtime error occurs when trying to use a reference that points to null.

```
String text = null;
System.out.println(text.length()); // NullPointerException
```

### Best Practices
1.	Use appropriate data types: Choose the smallest type that accommodates your data range
2.	Initialize variables: Always initialize variables when declaring them
3.	Check for null: Always verify reference types aren't null before using them
4.	Use meaningful variable names: Make your code self-documenting
5.	Be careful with casting: Understand potential data loss when casting between types

## Practice and Application

## Worked Problems

### Problem 1: Student Grade Calculator

Create a program that stores five test scores in an array and calculates the average grade.

Solution:

```
public class GradeCalculator {
    public static void main(String[] args) {
        int[] testScores = {85, 92, 78, 96, 88};
        
        int sum = 0;
        for (int score : testScores) {
            sum += score;
        }
        
        double average = (double) sum / testScores.length;
        System.out.println("Average grade: " + average);
        
        // Determine letter grade
        char letterGrade;
        if (average >= 90) {
            letterGrade = 'A';
        } else if (average >= 80) {
            letterGrade = 'B';
        } else if (average >= 70) {
            letterGrade = 'C';
        } else if (average >= 60) {
            letterGrade = 'D';
        } else {
            letterGrade = 'F';
        }
        
        System.out.println("Letter grade: " + letterGrade);
    }
}
```

### Problem 2: Simple Address Book
Build a HashMap-based address book that stores names and phone numbers.

Solution:

```
import java.util.HashMap;
import java.util.Scanner;

public class AddressBook {
    public static void main(String[] args) {
        HashMap<String, String> contacts = new HashMap<>();
        Scanner scanner = new Scanner(System.in);
        
        // Add some initial contacts
        contacts.put("John Doe", "555-1234");
        contacts.put("Jane Smith", "555-5678");
        contacts.put("Bob Johnson", "555-9012");
        
        System.out.println("Address Book");
        System.out.println("============");
        
        while (true) {
            System.out.println("\n1. View all contacts");
            System.out.println("2. Search for contact");
            System.out.println("3. Add contact");
            System.out.println("4. Exit");
            System.out.print("Choose an option: ");
            
            int choice = scanner.nextInt();
            scanner.nextLine(); // Consume newline
            
            switch (choice) {
                case 1:
                    System.out.println("\nAll Contacts:");
                    for (String name : contacts.keySet()) {
                        System.out.println(name + ": " + contacts.get(name));
                    }
                    break;
                    
                case 2:
                    System.out.print("Enter name to search: ");
                    String searchName = scanner.nextLine();
                    String phone = contacts.get(searchName);
                    if (phone != null) {
                        System.out.println(searchName + ": " + phone);
                    } else {
                        System.out.println("Contact not found");
                    }
                    break;
                    
                case 3:
                    System.out.print("Enter name: ");
                    String newName = scanner.nextLine();
                    System.out.print("Enter phone number: ");
                    String newPhone = scanner.nextLine();
                    contacts.put(newName, newPhone);
                    System.out.println("Contact added successfully");
                    break;
                    
                case 4:
                    System.out.println("Goodbye!");
                    return;
                    
                default:
                    System.out.println("Invalid option");
            }
        }
    }
}
```

## Progressive Exercises

Exercise 1: Basic Type Declaration
Declare variables of each primitive type and initialize them with appropriate values. Print all values to the console.

Exercise 2: Array Manipulation
Create an array of 10 integers. Fill it with random numbers between 1 and 100, then find and print the largest and smallest values.

Exercise 3: ArrayList Operations
Create an ArrayList of strings representing fruits. Add at least 5 fruits, then:
*	Print all fruits
*	Remove the fruit at index 2
*	Add a new fruit at the beginning
*	Print the updated list

Exercise 4: HashMap Practice
Create a HashMap that stores student names as keys and their ages as values. Add at least 5 students, then:
*	Find the oldest student
*	Print all students older than 20
*	Calculate the average age

Exercise 5: Type Casting Challenge
Write a program that:
*	Reads a decimal number from the user
*	Converts it to an integer (truncating decimals)
*	Converts the integer back to a double
*	Displays all three values and explains the differences

### Challenge Problems

Challenge 1: Data Type Converter

Create a program that can convert between different number representations (binary, decimal, hexadecimal). Use appropriate casting and validation.

Challenge 2: Mini Database

Build a simple inventory system using ArrayLists and HashMaps. Store product information (name, price, quantity) and provide operations to:
*	Add new products
*	Update quantities
*	Calculate total inventory value
*	Find products by name

Challenge 3: Advanced Collections

Create a program that processes a list of student records (name, grades) and calculates:
*	Each student's average grade
*	Class average
*	Students above/below class average
*	Grade distribution (A, B, C, D, F counts)

## Chapter Summary

### Key Points Recap
1.	Java's Type System: Java uses strong typing with two main categories - primitive types and reference types
2.	Primitive Types: Store simple values directly (int, double, char, boolean, etc.)
3.	Reference Types: Store references to objects (String, arrays, Collections)
4.	Type Casting: Implicit casting is automatic and safe; explicit casting requires programmer intervention
5.	String Comparison: Use .equals() for content comparison, not ==
6.	Arrays vs Collections: Arrays have fixed size; Collections like ArrayList are dynamic
7.	Memory Management: Understanding how Java stores primitives vs references is crucial for correct programming

## Terminology Review
*	Primitive Type: Basic data type that stores simple values directly
*	Reference Type: Type that stores a reference to an object in memory
*	Type Casting: Converting a value from one type to another
*	Implicit Casting: Automatic type conversion that doesn't lose data
*	Explicit Casting: Manual type conversion that may lose data
*	Strong Typing: Requirement that all variables have declared types
*	Array: Fixed-size collection of elements of the same type
*	ArrayList: Dynamic collection that can grow and shrink
*	HashMap: Collection that stores key-value pairs for fast lookup

## Connections to Future Topics
The concepts covered in this chapter form the foundation for:
*	Object-Oriented Programming: Understanding reference types is essential for working with objects
*	Exception Handling: Type-related errors are common sources of exceptions
*	Generics: Type parameters in collections will be explored in detail
*	Memory Management: Understanding primitive vs reference storage underlies garbage collection
*	Performance Optimization: Choosing appropriate data types affects program efficiency

## Assessment Materials
Self-Check Questions
1.	What is the difference between a primitive type and a reference type in Java?
2.	Why does "hello" == "hello" sometimes return true and sometimes return false?
3.	When is implicit type casting performed automatically?
4.	What happens when you cast a double to an int?
5.	When should you use an ArrayList instead of an array?
6.	How do you properly compare two String objects for equality?
7.	What is the purpose of the diamond operator (<>) in generic declarations?
8.	Why might you choose a HashMap over an ArrayList for storing data?

## Programming Exercises
1.	Type Declaration Practice: Write a program that declares and initializes at least one variable of each primitive type. Display all values in a formatted table.
2.	Array Statistics: Create an array of 20 random integers between 1 and 100. Calculate and display:
o	The sum of all numbers
o	The average value
o	The largest and smallest values
o	How many numbers are above average
3.	Collection Comparison: Implement the same functionality using both an array and an ArrayList. Compare the code complexity and explain when you might choose each approach.
4.	String Processing: Write a program that takes a sentence from the user and:
o	Counts the number of words
o	Finds the longest word
o	Converts the sentence to title case
o	Reverses the order of words
5.	Data Structure Integration: Create a program that uses multiple data structures together:
o	An ArrayList to store student names
o	A HashMap to store student grades
o	Calculate class statistics and display results

## Review Problems
1.	Debug This Code: Identify and fix the errors in the following code snippet:

```
public class BuggyCode {
    public static void main(String[] args) {
        int number;
        double result = number / 2.0;
        
        String text1 = "Hello";
        String text2 = "Hello";
        if (text1 == text2) {
            System.out.println("Strings are equal");
        }
        
        int[] array = new int[5];
        for (int i = 0; i <= array.length; i++) {
            array[i] = i * 2;
        }
    }
}
```

2.	Design Question: You're building a contact management system. Explain your choice of data structures for:
o	Storing contact names
o	Storing phone numbers associated with names
o	Storing multiple phone numbers per contact
o	Searching for contacts by partial name match

3.	Performance Analysis: Compare the time complexity of:
o	Finding an element in an array vs ArrayList
o	Finding a value by key in a HashMap
o	Adding an element to an array vs ArrayList
o	Explain when each choice would be most appropriate

_Understanding Java's type system and data structures is fundamental to becoming a proficient Java programmer. These concepts will serve as the building blocks for more advanced topics in object-oriented programming, algorithm design, and software architecture._

