# Week 4 - CH 4 - DRAFT
# Chapter 4: Conditional Logic and Decision

## Learning Objectives

By the end of this chapter, you will be able to:
* Implement conditional statements in Java using if, else if, else, and switch
* Apply logical operators (&&, ||, !) and comparison operators (==, !=, <, >, <=, >=)
* Structure nested conditions and use the ternary operator effectively
* Understand and apply operator precedence in complex expressions
* Use conditional logic to solve real-world problems including simulations, games, and
data validation
* Recognize and avoid common conditional logic errors

## Chapter Overview
Decision-making is at the heart of programming. Every useful program must be able to
evaluate conditions and choose different paths of execution based on those conditions.
Whether you're building a simple calculator that handles division by zero, a game that
responds to player choices, or a complex system that validates user input, conditional logic is
essential.
This chapter introduces you to Java's conditional statements and logical operators. You'll
learn how to write programs that can make intelligent decisions, handle different scenarios,
and respond appropriately to varying inputs. We'll explore both simple and complex
conditional structures, from basic if-else statements to sophisticated nested conditions and
switch statements.

## Prerequisites Review
Before diving into conditional logic, ensure you're comfortable with:
* Basic Java syntax and variable declarations
* Primitive data types (int, double, boolean, char)
* Basic arithmetic operations
* String operations and comparisons
* Understanding of true and false boolean values

### Other interactive resources
[switch](https://www.w3schools.com/java/java_switch.asp)
[if if-else](https://www.w3schools.com/java/java_conditions.asp)
[boolean](https://www.w3schools.com/java/java_booleans.asp)


## Conceptual Foundation

### What is Conditional Logic?
Conditional logic allows programs to make decisions based on certain conditions. Instead of
executing the same sequence of instructions every time, programs can choose different paths
based on data values, user input, or other factors.Think of conditional logic like a flowchart:
* Condition: A question that can be answered with true or false
* Branch: Different paths the program can take based on the answer
* Decision Point: Where the program evaluates the condition and chooses a path

### Boolean Expressions
At the core of conditional logic are boolean expressions—expressions that evaluate to either
true or false. These expressions typically involve:
1. Comparison operators that compare two values
2. Logical operators that combine multiple conditions
3. Boolean variables that store true/false values

### Real-World Analogies
Conditional logic mirrors decision-making in daily life:
* If it's raining, then take an umbrella
* If the traffic light is red, then stop, else proceed
* If you're hungry and it's lunchtime, then eat lunch

### The Decision-Making Process
Every conditional statement follows this pattern:
1. Evaluate the condition
2. Compare the result to true or false
3. Execute the appropriate block of code
4. Continue with the rest of the program

## Syntax and Mechanics
### Comparison Operators

Comparison operators create boolean expressions by comparing two values:
Operator Meaning Example Result
```
== Equal to 5 == 5 true
!= Not equal to 5 != 3 true
< Less than 3 < 5 true
> Greater than 5 > 3 true
<= Less than or equal 5 <= 5 true
>= Greater than or equal 5 >= 3 true
```

Important Note: Remember that == is used for comparison, while = is used for assignment!

### Logical Operators
Logical operators combine multiple boolean expressions:

Operator Meaning Example Result
```
&& AND (both must be true) true && false false
|| OR (at least one must be true) true || false true
! NOT (reverses the boolean value) !true false
```

### Truth Tables:
AND (&&) Operator:
```
A B A && B
true true true
true false false
false true false
false false false
```

OR (||) Operator:
```
A B A || B
true true true
true false true
false true true
false false false
```

### The if Statement
The basic if statement executes code only when a condition is true:

```
if (condition) {
// Code to execute if condition is true
}
```

Example:
```
int temperature = 25;
if (temperature > 20) {
System.out.println("It's warm outside!");
}
```

### The if-else Statement
The if-else statement provides an alternative path when the condition is false:

```
if (condition) {
// Code to execute if condition is true
} else {// Code to execute if condition is false
}
```

Example:
```
int age = 17;
if (age >= 18) {
System.out.println("You can vote!");
} else {
System.out.println("You cannot vote yet.");
}
```

### The if-else if-else Statement
For multiple conditions, use else if:

```
if (condition1) {
// Code for condition1
} else if (condition2) {
// Code for condition2
} else if (condition3) {
// Code for condition3
} else {
// Code if no conditions are true
}
```

Example:

```
int score = 85;
if (score >= 90) {
System.out.println("Grade: A");
} else if (score >= 80) {
System.out.println("Grade: B");
} else if (score >= 70) {
System.out.println("Grade: C");
} else if (score >= 60) {
System.out.println("Grade: D");
} else {
System.out.println("Grade: F");
}
```
### The switch Statement
The switch statement is useful when comparing a variable against multiple specific values:
```
switch (variable) {
case value1:
// Code for value1
break;
case value2:
// Code for value2
break;
default:
// Code if no cases match
}
```

Example:
```
int dayOfWeek = 3;
switch (dayOfWeek) {
case 1:
System.out.println("Monday");
break;
case 2:
System.out.println("Tuesday");
break;
case 3:
System.out.println("Wednesday");
break;
case 4:
System.out.println("Thursday");
break;
case 5:
System.out.println("Friday");
break;
default:
System.out.println("Weekend");
}
```

### The Ternary Operator
The ternary operator is a compact way to write simple if-else statements:
```
variable = (condition) ? valueIfTrue : valueIfFalse;
```

Example:
```
int x = 10;
String result = (x > 5) ? "Greater than 5" : "5 or less";
System.out.println(result); // Output: "Greater than 5"
```

### Operator Precedence
When multiple operators are used in an expression, Java follows specific precedence rules:
1. ! (NOT) - highest precedence
2. <, <=, >, >= (comparison operators)
3. ==, != (equality operators)
4. && (AND)
5. || (OR) - lowest precedence

Example:
```
boolean result = 5 > 3 && 2 < 4 || false;
// Evaluation order: (5 > 3) && (2 < 4) || false
// Result: true && true || false = true || false = true
```

Use parentheses for clarity:
```
boolean result = (5 > 3 && 2 < 4) || false; // More readable
```

## Guided Examples

Example 1: Simple Decision Making (Building Understanding)
Let's create a program that determines if someone can get a driver's license:
```
public class DriverLicenseChecker {
public static void main(String[] args) {
int age = 16;
boolean hasPermit = true;
boolean passedTest = true;
System.out.println("Driver's License Eligibility Checker");
System.out.println("Age: " + age);
System.out.println("Has permit: " + hasPermit);
System.out.println("Passed test: " + passedTest);
if (age >= 16 && hasPermit && passedTest) {
System.out.println("脥 � Eligible for driver's license!");
} else {
System.out.println(" Not eligible for driver's license.");
// Provide specific feedback
if (age < 16) {
System.out.println("Reason: Must be at least 16 years
old.");
} else if (!hasPermit) {
System.out.println("Reason: Must have a learner's
permit.");
} else if (!passedTest) {
System.out.println("Reason: Must pass the driving test.");
}
}
}
}
```

Output:
```
Driver's License Eligibility Checker
Age: 16
Has permit: true
Passed test: true
Eligible for driver's license!
```

Key Concepts Demonstrated:
* Logical AND operator (&&) to combine multiple conditions
* Nested if statements for detailed feedback
* Boolean variables to store true/false states

### Example 2: Grade Calculator with Multiple Conditions (Practical Application)
Now let's create a more complex program that calculates letter grades and provides feedback:
```
public class GradeCalculator {
public static void main(String[] args) {
int score = 87;
char letterGrade;String feedback;
System.out.println("Grade Calculator");
System.out.println("Score: " + score);
// Determine letter grade using if-else if chain
if (score >= 97) {
letterGrade = 'A';
feedback = "Excellent work!";
} else if (score >= 93) {
letterGrade = 'A';
feedback = "Great job!";
} else if (score >= 90) {
letterGrade = 'A';
feedback = "Very good!";
} else if (score >= 87) {
letterGrade = 'B';
feedback = "Good work!";
} else if (score >= 83) {
letterGrade = 'B';
feedback = "Satisfactory.";
} else if (score >= 80) {
letterGrade = 'B';
feedback = "Needs improvement.";
} else if (score >= 77) {
letterGrade = 'C';
feedback = "Below average.";
} else if (score >= 73) {
letterGrade = 'C';
feedback = "Concerning performance.";
} else if (score >= 70) {
letterGrade = 'C';
feedback = "Minimum passing grade.";
} else if (score >= 67) {
letterGrade = 'D';
feedback = "Poor performance.";
} else if (score >= 65) {
letterGrade = 'D';
feedback = "Barely passing.";
} else {
letterGrade = 'F';
feedback = "Failing grade.";
}
System.out.println("Letter Grade: " + letterGrade);
System.out.println("Feedback: " + feedback);
// Additional analysis using ternary operator
String status = (letterGrade == 'F') ? "FAILING" : "PASSING";
System.out.println("Status: " + status);
// Determine if retake is needed
boolean needsRetake = (score < 70);
if (needsRetake) {
System.out.println("Retake required!");
}
}
}
```

Output:
```
Grade CalculatorScore: 87
Letter Grade: B
Feedback: Good work!
Status: PASSING
```

Key Concepts Demonstrated:
* Extended if-else if chains for multiple conditions
* Character variables for storing letter grades
* Ternary operator for concise conditional assignment
* Boolean expressions for additional logic

Example 3: Game Logic with Switch Statement (Advanced Integration)
Let's create a Rock-Paper-Scissors game that demonstrates complex conditional logic:

```
public class RockPaperScissors {
public static void main(String[] args) {
// Simulate player moves (1=Rock, 2=Paper, 3=Scissors)
int player1Move = 1; // Rock
int player2Move = 3; // Scissors
String player1Choice = "";
String player2Choice = "";
// Convert numeric moves to text using switch
switch (player1Move) {
case 1:
player1Choice = "Rock";
break;
case 2:
player1Choice = "Paper";
break;
case 3:
player1Choice = "Scissors";
break;
default:
player1Choice = "Invalid";
}
switch (player2Move) {
case 1:
player2Choice = "Rock";
break;
case 2:
player2Choice = "Paper";
break;
case 3:
player2Choice = "Scissors";
break;
default:
player2Choice = "Invalid";
}
System.out.println("Rock-Paper-Scissors Game");
System.out.println("Player 1: " + player1Choice);
System.out.println("Player 2: " + player2Choice);
System.out.println();// Determine winner using complex conditional logic
String result;
if (player1Move == player2Move) {
result = "It's a tie!";
} else if ((player1Move == 1 && player2Move == 3) || // Rock beats
Scissors
(player1Move == 2 && player2Move == 1) || // Paper
beats Rock
(player1Move == 3 && player2Move == 2)) { // Scissors
beats Paper
result = "Player 1 wins!";
} else if ((player2Move == 1 && player1Move == 3) || // Rock beats
Scissors
(player2Move == 2 && player1Move == 1) || // Paper
beats Rock
(player2Move == 3 && player1Move == 2)) { // Scissors
beats Paper
result = "Player 2 wins!";
} else {
result = "Invalid game state!";
}
System.out.println("Result: " + result);
// Provide explanation using nested conditions
if (!result.equals("It's a tie!") && !result.equals("Invalid gamestate!")) {
System.out.println();
System.out.println("Explanation:");
if (result.equals("Player 1 wins!")) {
if (player1Move == 1) {
System.out.println("Rock crushes Scissors!");
} else if (player1Move == 2) {
System.out.println("Paper covers Rock!");
} else if (player1Move == 3) {
System.out.println("Scissors cuts Paper!");
}
} else {
if (player2Move == 1) {
System.out.println("Rock crushes Scissors!");
} else if (player2Move == 2) {
System.out.println("Paper covers Rock!");
} else if (player2Move == 3) {
System.out.println("Scissors cuts Paper!");
}
}
}
}
}
```

Output:

```
Rock-Paper-Scissors Game
Player 1: Rock
Player 2: Scissors
Result: Player 1 wins!
Explanation:Rock crushes Scissors!
```

Key Concepts Demonstrated:
* Switch statements for clean value mapping
* Complex logical expressions with multiple OR conditions
* Nested conditional logic for detailed explanations
* String comparison using .equals() method
* Integration of multiple conditional structures

Common Pitfalls and Debugging

### Pitfall 1: Assignment vs. Comparison
Problem: Using = instead of == in conditions
```
// WRONG: This assigns 5 to x, doesn't compare
if (x = 5) { // Compiler error!
System.out.println("x is 5");
}
// CORRECT: This compares x to 5
if (x == 5) {
System.out.println("x is 5");
}
```

Solution: Remember that = is for assignment, == is for comparison.

### Pitfall 2: Missing break Statements in Switch
Problem: Forgetting break statements causes "fall-through"

```
// WRONG: Without break, multiple cases execute
int day = 2;
switch (day) {
case 1:
System.out.println("Monday");
// Missing break!
case 2:
System.out.println("Tuesday");
// Missing break!
case 3:
System.out.println("Wednesday");
break;
}
// Output: Tuesday, Wednesday (both print!)
// CORRECT: With proper break statements
switch (day) {
case 1:
System.out.println("Monday");
break;
case 2:
System.out.println("Tuesday");
break;
case 3:
System.out.println("Wednesday");break;
}
// Output: Tuesday (only this prints)
```

Solution: Always include break statements unless you intentionally want fall-through
behavior.

### Pitfall 3: Operator Precedence Confusion

Problem: Misunderstanding the order of operations

```
// Potentially confusing
boolean result = 5 > 3 && 2 < 4 || false && true;
// CORRECT: Use parentheses for clarity
boolean result = ((5 > 3) && (2 < 4)) || (false && true);
```

Solution: Use parentheses to make your intentions clear, even when not strictly necessary.

### Pitfall 4: Logical Operator Misuse

Problem: Confusing && and || operators

```
// WRONG: This will never be true
if (age < 18 && age > 65) { // age cannot be both less than 18 AND greater
than 65
System.out.println("Special discount");
}
// CORRECT: Use OR for either condition
if (age < 18 || age > 65) { // age can be less than 18 OR greater than 65
System.out.println("Special discount");
}
```

Solution: Think carefully about whether you need AND (both conditions) or OR (either
condition).

### Pitfall 5: String Comparison Errors

Problem: Using == to compare strings

```
String name1 = "John";
String name2 = new String("John");
// WRONG: This compares object references, not content
if (name1 == name2) { // May be false even if strings are identical
System.out.println("Names match");
}
// CORRECT: Use .equals() for string content comparison
if (name1.equals(name2)) { // Compares actual string content
System.out.println("Names match");
}
```

Solution: Always use .equals() to compare string content, not ==.Debugging Strategies
1. Add debug output to see what conditions are being evaluated:
```
System.out.println("Checking: x = " + x + ", y = " + y);
if (x > y) {
System.out.println("x is greater than y");
}
```
2. Break complex conditions into smaller parts:
```
// Instead of one complex condition
if (age >= 18 && hasLicense && !isDrunk && hasInsurance) {
// ...
}
// Break it down for easier debugging
boolean isAdult = age >= 18;
boolean canDrive = hasLicense && !isDrunk;
boolean isInsured = hasInsurance;
System.out.println("isAdult: " + isAdult);
System.out.println("canDrive: " + canDrive);
System.out.println("isInsured: " + isInsured);
if (isAdult && canDrive && isInsured) {
// ...
}
```

3. Use the debugger to step through conditional logic
4. Test edge cases and boundary conditions
5. Verify boolean expressions with simple test cases

## Practice and Application

### Worked Problem: ATM Transaction Validator
Problem: Create a program that validates ATM transactions based on multiple conditions.

Requirements:
* Account must have sufficient balance
* Daily withdrawal limit must not be exceeded
* ATM must have enough cash
* Transaction amount must be positive and a multiple of 20

Solution:
```
public class ATMValidator {
public static void main(String[] args) {
// Account information
double accountBalance = 1500.00;
double dailyWithdrawnSoFar = 200.00;
double dailyLimit = 1000.00;
// ATM informationdouble atmCashAvailable = 5000.00;
// Transaction request
double requestedAmount = 300.00;
System.out.println("ATM Transaction Validator");
System.out.println("Account Balance: $" + accountBalance);
System.out.println("Daily Limit: $" + dailyLimit);
System.out.println("Already Withdrawn Today: $" + dailyWithdrawnSoFar);
System.out.println("ATM Cash Available: $" + atmCashAvailable);
System.out.println("Requested Amount: $" + requestedAmount);
System.out.println();
// Validation checks
boolean sufficientBalance = requestedAmount <= accountBalance;
boolean withinDailyLimit = (dailyWithdrawnSoFar + requestedAmount)
<= dailyLimit;
boolean atmHasCash = requestedAmount <= atmCashAvailable;
boolean validAmount = requestedAmount > 0 && requestedAmount % 20 == 0;
System.out.println("Validation Results:");
System.out.println("Sufficient Balance: " + sufficientBalance);
System.out.println("Within Daily Limit: " + withinDailyLimit);
System.out.println("ATM Has Cash: " + atmHasCash);
System.out.println("Valid Amount: " + validAmount);
System.out.println();
// Final decision
if (sufficientBalance && withinDailyLimit && atmHasCash && validAmount) {
System.out.println("Transaction APPROVED");
System.out.println("Please take your cash: $" + requestedAmount);
// Update balances
double newBalance = accountBalance - requestedAmount;
double newDailyTotal = dailyWithdrawnSoFar + requestedAmount;
System.out.println("New Account Balance: $" + newBalance);
System.out.println("Daily Withdrawal Total: $" + newDailyTotal);
} else {
System.out.println("Transaction DECLINED");
System.out.println("Reason(s):");
if (!sufficientBalance) {
System.out.println("- Insufficient account balance");
}
if (!withinDailyLimit) {
double exceededBy = (dailyWithdrawnSoFar + requestedAmount)
- dailyLimit;
System.out.println("- Exceeds daily limit by $" +
exceededBy);
}
if (!atmHasCash) {
System.out.println("- ATM does not have sufficient cash");
}
if (!validAmount) {
if (requestedAmount <= 0) {System.out.println("- Amount must be positive");
} else {
System.out.println("- Amount must be a multiple of
$20");
}
}
}
}
}
```

Key Insights:
* Separate validation logic into individual boolean variables for clarity
* Combine conditions using logical AND for final decision
* Provide specific error messages for each validation failure
* Use modulo operator (%) to check for multiples

### Progressive Exercises

Exercise 1: Temperature Converter with Validation Create a program that:
* Converts between Celsius and Fahrenheit
* Validates that temperatures are within reasonable ranges
* Provides warnings for extreme temperatures

Exercise 2: Password Strength Checker Build a program that evaluates password strength
based on:
* Length (at least 8 characters)
* Contains uppercase letters
* Contains lowercase letters
* Contains numbers
* Contains special characters

Exercise 3: Shipping Calculator Create a shipping cost calculator that considers:
* Package weight and dimensions
* Shipping distance
* Delivery speed (standard, express, overnight)
* Special handling requirements

Exercise 4: Grade Point Average Calculator Build a program that:
* Accepts letter grades and credit hours
* Calculates GPA using 4.0 scale
* Determines academic standing (Dean's List, Probation, etc.)

## Challenge Problems

Challenge 1: Leap Year Calculator Create a program that determines if a year is a leap year
using these rules:• Divisible by 4 AND not divisible by 100
* OR divisible by 400

Challenge 2: Triangle Classifier Given three side lengths, classify the triangle as:
* Equilateral (all sides equal)
* Isosceles (two sides equal)
* Scalene (no sides equal)
* Invalid (doesn't form a triangle)

Challenge 3: Poker Hand Evaluator Create a simplified poker hand evaluator that
identifies:
* Pair
* Two Pair
* Three of a Kind
* Straight
* Flush

## Chapter Summary
### Key Points Recap
1. Conditional statements allow programs to make decisions based on data
2. Comparison operators (==, !=, <, >, <=, >=) create boolean expressions
3. Logical operators (&&, ||, !) combine multiple conditions
4. if-else statements provide branching logic for different scenarios
5. switch statements efficiently handle multiple specific value comparisons
6. Operator precedence determines evaluation order in complex expressions
7. String comparison requires .equals() method, not == operator
8. Debugging conditional logic requires careful testing of all possible paths

### Terminology Review
* Conditional Statement: Code that executes based on a condition
* Boolean Expression: Expression that evaluates to true or false
* Comparison Operator: Operator that compares two values
* Logical Operator: Operator that combines boolean expressions
* Short-Circuit Evaluation: Logical operators that stop evaluating once result is
determined
* Ternary Operator: Compact conditional expression using ? :
* Fall-Through: When switch cases execute without break statements
* Operator Precedence: Order in which operators are evaluated

## Connections to Future Topics
The conditional logic concepts you've learned will be essential for:
* Loops and Iteration: Using conditions to control loop execution
* Methods and Functions: Implementing parameter validation and return logic• Object-Oriented Programming: Controlling object behavior and state
* Exception Handling: Making decisions about error recovery
* Data Structures: Implementing conditional operations on collections
* Algorithm Design: Creating efficient decision-making processes

## Assessment Materials
Self-Check Questions
1. What is the difference between = and == in Java?
2. Which logical operator has higher precedence: && or ||?
3. What keyword prevents fall-through in a switch statement?
4. How do you write a condition that checks if a number is between 5 and 10 (inclusive)?
5. Why should you use .equals() instead of == when comparing strings?
6. What is the result of !true && false || true?
7. When would you use a switch statement instead of if-else?
8. How does short-circuit evaluation work with logical operators?

## Programming Exercises
Exercise A: Number Classifier Write a program that classifies a number as:
* Positive, negative, or zero
* Even or odd
* Single digit, double digit, or multiple digits

Exercise B: BMI Calculator Create a BMI calculator that:
* Calculates BMI from height and weight
* Classifies result as underweight, normal, overweight, or obese
* Provides health recommendations

Exercise C: Quadratic Equation Solver Build a program that:
* Accepts coefficients a, b, c for ax² + bx + c = 0
* Determines if equation has real solutions
* Calculates and displays solutions if they exist

Exercise D: Menu-Driven Calculator Create a calculator that:
* Displays a menu of operations
* Accepts user choice and operands
* Performs calculation and displays result
* Handles invalid inputs gracefully

Review Problems
1. Debug the Code: Find and fix the errors in this conditional statement:
```
String grade = "B";if (grade = "A") {
System.out.println("Excellent!");
} else if (grade = "B") {
System.out.println("Good job!");
} else {
System.out.println("Keep trying!");
}
```

2. Predict the Output: What will this code print?
```
int x = 10;
int y = 5;
boolean result = x > y && y > 0 || x < 0;
System.out.println(result);
```

3. Complete the Logic: Fill in the missing condition:
```
int age = 25;
boolean hasLicense = true;
if (/* missing condition */) {
System.out.println("Can rent a car");
} else {
System.out.println("Cannot rent a car");
}
```

4. Refactor to Switch: Convert this if-else chain to a switch statement:
```
char grade = 'B';
if (grade == 'A') {
System.out.println("90-100");
} else if (grade == 'B') {
System.out.println("80-89");
} else if (grade == 'C') {
System.out.println("70-79");
} else {
System.out.println("Below 70");
}
```

_With conditional logic, your programs transform from simple calculators to intelligent systems that can analyze, decide, and respond. This fundamental skill opens the door to creating sophisticated applications that adapt to real-world complexity._