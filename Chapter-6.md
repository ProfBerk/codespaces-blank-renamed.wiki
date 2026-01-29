Chapter 6: Working with Code - Project Setup and Documentation
Chapter Opening
Learning Objectives
By the end of this chapter, you will be able to:
•	Set up a Java project in VS Code using Maven for dependency management
•	Understand and properly use Java packages, folders, and source directory structure
•	Use Java documentation (JavaDocs) to explore unfamiliar methods and classes
•	Integrate third-party APIs and libraries into Java projects
•	Interpret unfamiliar Java code using documentation and IDE tools
•	Work effectively with lists of strings and maps from real-world data sources
Chapter Overview
This chapter bridges the gap between writing simple Java programs and developing professional software applications. You'll learn to navigate the Java ecosystem, understand project structure, and leverage documentation to work with unfamiliar code. These skills are essential for real-world software development, where programmers spend more time reading, understanding, and integrating existing code than writing new code from scratch.
Prerequisites Review
Before proceeding, ensure you understand:
•	Basic Java syntax and data types (from Chapter 5)
•	Object-oriented programming concepts
•	File system navigation and directory structures
•	Basic command-line operations
Conceptual Foundation
Core Concepts Introduction
Professional Java development relies on several key organizational concepts that distinguish it from simple programming exercises:
Project Structure: Java applications follow standardized directory layouts that separate source code, resources, and compiled files. This organization enables build tools to automatically compile, test, and package applications.
Package System: Java's package system provides a hierarchical namespace that prevents naming conflicts and organizes related classes logically. Packages correspond directly to directory structures in the file system.
Dependency Management: Modern Java applications depend on external libraries and frameworks. Build tools like Maven automate the process of downloading, configuring, and linking these dependencies.
Documentation Integration: Java's built-in documentation system (JavaDoc) provides comprehensive information about classes, methods, and their usage directly within the development environment.
Theoretical Background
The Java development ecosystem evolved from simple single-file programs to complex, multi-module applications that integrate dozens of external libraries. This evolution necessitated sophisticated tooling:
Build Automation: Tools like Maven and Gradle automate repetitive tasks such as compilation, testing, and packaging. They use declarative configuration files (like pom.xml) to specify project requirements.
Integrated Development Environments (IDEs): Modern IDEs provide intelligent code completion, real-time error detection, debugging tools, and integrated documentation access. These features dramatically increase developer productivity.
API Documentation: The JavaDoc system generates comprehensive documentation directly from source code comments, ensuring that documentation stays synchronized with code changes.
Why This Matters (Real-world Context)
Professional software development involves working with existing codebases, integrating third-party libraries, and collaborating with teams. The ability to quickly understand unfamiliar code, navigate large projects, and leverage existing solutions is more valuable than writing everything from scratch. Companies value developers who can efficiently work with established tools and conventions rather than those who insist on reinventing solutions.
Syntax and Mechanics
Formal Syntax Reference
Maven Project Structure
my-java-project/
├── pom.xml                 # Maven configuration file
├── src/
│   ├── main/
│   │   ├── java/           # Source code directory
│   │   │   └── org/
│   │   │       └── example/
│   │   │           └── Main.java
│   │   └── resources/      # Resource files (images, config)
│   └── test/
│       └── java/           # Test source code
└── target/                 # Compiled output (generated)
Basic pom.xml Structure
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <groupId>org.example</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0-SNAPSHOT</version>
    
    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>
    
    <dependencies>
        <!-- Dependencies will be added here -->
    </dependencies>
</project>
Package Declaration and Imports
package org.example.utilities;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Map;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

public class DataProcessor {
    // Class implementation
}
JavaDoc Comment Structure
/**
 * Brief description of the class or method.
 * 
 * Detailed description providing context, usage examples,
 * and important notes about the implementation.
 * 
 * @param parameterName Description of the parameter
 * @return Description of the return value
 * @throws ExceptionType Description of when this exception occurs
 * @since Version when this was added
 * @author Author name
 */
public ReturnType methodName(ParameterType parameterName) {
    // Implementation
}
Step-by-Step Explanations
Setting Up a Maven Project
Step 1: Project Creation Maven follows a standard directory layout called "Standard Directory Layout." This convention ensures that any Maven project has a predictable structure:
•	src/main/java: Contains production source code
•	src/test/java: Contains test source code
•	src/main/resources: Contains configuration files and resources
•	target/: Contains compiled classes and build artifacts (generated automatically)
Step 2: Understanding pom.xml The Project Object Model (POM) file defines:
•	Project coordinates: groupId, artifactId, and version uniquely identify your project
•	Dependencies: External libraries your project needs
•	Build configuration: Compiler settings, plugins, and build lifecycle customization
Step 3: Package Structure Java packages must match directory structure exactly. If your class declares package org.example.utils;, it must be located in src/main/java/org/example/utils/ClassName.java.
Working with Java Documentation
Accessing JavaDocs Modern IDEs provide several ways to access documentation:
1.	Hover tooltip: Hover over any method or class name
2.	Quick documentation: Press F1 or Ctrl+Q (IDE-specific)
3.	Go to definition: F12 to view source code
4.	Online JavaDocs: Official Oracle documentation website
Reading JavaDoc Structure JavaDoc pages contain several key sections:
•	Class hierarchy: Shows inheritance relationships
•	Constructor summary: Available constructors and their parameters
•	Method summary: Brief overview of all public methods
•	Field summary: Public fields and constants
•	Detailed descriptions: Comprehensive explanations with examples
Integrating External Libraries
Adding Dependencies Maven dependencies are specified in the <dependencies> section of pom.xml:
<dependencies>
    <dependency>
        <groupId>com.google.code.gson</groupId>
        <artifactId>gson</artifactId>
        <version>2.10.1</version>
    </dependency>
</dependencies>
Maven Coordinates Each dependency is identified by three coordinates:
•	groupId: Organization or company (reverse domain name)
•	artifactId: Specific library name
•	version: Library version number
Syntax Variations
Import Statement Variations
// Specific imports (recommended)
import java.util.ArrayList;
import java.util.HashMap;

// Wildcard imports (use sparingly)
import java.util.*;

// Static imports (for utility methods)
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;
Package Naming Conventions
// Standard convention: reverse domain name
package com.company.project.module;

// Educational/example code
package org.example.utilities;

// Open source projects
package org.apache.commons.lang3;
Guided Examples
Simple Example: Basic Maven Project Setup
Let's create a simple Maven project that demonstrates proper structure and documentation usage:
pom.xml:
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <groupId>org.example</groupId>
    <artifactId>date-calculator</artifactId>
    <version>1.0-SNAPSHOT</version>
    
    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>
</project>
src/main/java/org/example/DateCalculator.java:
package org.example;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.temporal.ChronoUnit;

/**
 * A simple date calculation utility demonstrating JavaDoc usage
 * and standard Java time API integration.
 * 
 * @author Student Developer
 * @version 1.0
 */
public class DateCalculator {
    
    /**
     * Calculates the number of days between two dates.
     * 
     * @param startDate The starting date in YYYY-MM-DD format
     * @param endDate The ending date in YYYY-MM-DD format
     * @return The number of days between the dates
     * @throws java.time.format.DateTimeParseException if date format is invalid
     */
    public static long daysBetween(String startDate, String endDate) {
        LocalDate start = LocalDate.parse(startDate);
        LocalDate end = LocalDate.parse(endDate);
        return ChronoUnit.DAYS.between(start, end);
    }
    
    /**
     * Gets the current date formatted as a string.
     * 
     * @return Today's date in YYYY-MM-DD format
     */
    public static String getCurrentDate() {
        return LocalDate.now().format(DateTimeFormatter.ISO_LOCAL_DATE);
    }
    
    public static void main(String[] args) {
        // Demonstrate usage
        System.out.println("Today's date: " + getCurrentDate());
        
        String christmas = "2025-12-25";
        String today = getCurrentDate();
        
        long daysUntilChristmas = daysBetween(today, christmas);
        System.out.println("Days until Christmas: " + daysUntilChristmas);
    }
}
This example demonstrates:
•	Proper package structure
•	JavaDoc documentation
•	Use of standard Java APIs
•	Maven project layout
Intermediate Example: Working with External Libraries
Let's create a project that uses an external JSON library to process data:
pom.xml (with dependency):
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <groupId>org.example</groupId>
    <artifactId>json-processor</artifactId>
    <version>1.0-SNAPSHOT</version>
    
    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>
    
    <dependencies>
        <dependency>
            <groupId>com.google.code.gson</groupId>
            <artifactId>gson</artifactId>
            <version>2.10.1</version>
        </dependency>
    </dependencies>
</project>
src/main/java/org/example/Student.java:
package org.example;

/**
 * Represents a student with basic information.
 * This class is designed to work with JSON serialization.
 */
public class Student {
    private String name;
    private int age;
    private String major;
    private double gpa;
    
    // Default constructor required for JSON deserialization
    public Student() {}
    
    public Student(String name, int age, String major, double gpa) {
        this.name = name;
        this.age = age;
        this.major = major;
        this.gpa = gpa;
    }
    
    // Getters and setters
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
    
    public String getMajor() { return major; }
    public void setMajor(String major) { this.major = major; }
    
    public double getGpa() { return gpa; }
    public void setGpa(double gpa) { this.gpa = gpa; }
    
    @Override
    public String toString() {
        return String.format("Student{name='%s', age=%d, major='%s', gpa=%.2f}", 
                           name, age, major, gpa);
    }
}
src/main/java/org/example/JsonProcessor.java:
package org.example;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.reflect.TypeToken;
import java.lang.reflect.Type;
import java.util.ArrayList;
import java.util.List;

/**
 * Demonstrates JSON processing using the Gson library.
 * Shows how to work with external dependencies and documentation.
 */
public class JsonProcessor {
    
    private static final Gson gson = new GsonBuilder()
            .setPrettyPrinting()
            .create();
    
    /**
     * Converts a Student object to JSON string.
     * 
     * @param student The student object to convert
     * @return JSON representation of the student
     */
    public static String studentToJson(Student student) {
        return gson.toJson(student);
    }
    
    /**
     * Converts JSON string back to Student object.
     * 
     * @param json JSON string representing a student
     * @return Student object created from JSON
     */
    public static Student jsonToStudent(String json) {
        return gson.fromJson(json, Student.class);
    }
    
    /**
     * Processes a list of students and returns those with GPA above threshold.
     * 
     * @param studentsJson JSON array of students
     * @param gpaThreshold Minimum GPA threshold
     * @return List of students with GPA above threshold
     */
    public static List<Student> filterHighPerformers(String studentsJson, double gpaThreshold) {
        Type listType = new TypeToken<ArrayList<Student>>(){}.getType();
        List<Student> students = gson.fromJson(studentsJson, listType);
        
        List<Student> highPerformers = new ArrayList<>();
        for (Student student : students) {
            if (student.getGpa() >= gpaThreshold) {
                highPerformers.add(student);
            }
        }
        
        return highPerformers;
    }
    
    public static void main(String[] args) {
        // Create sample students
        Student alice = new Student("Alice Johnson", 20, "Computer Science", 3.8);
        Student bob = new Student("Bob Smith", 19, "Mathematics", 3.2);
        Student charlie = new Student("Charlie Brown", 21, "Physics", 3.9);
        
        // Convert to JSON
        System.out.println("=== Individual Student JSON ===");
        String aliceJson = studentToJson(alice);
        System.out.println(aliceJson);
        
        // Create list and convert to JSON
        List<Student> students = new ArrayList<>();
        students.add(alice);
        students.add(bob);
        students.add(charlie);
        
        String studentsJson = gson.toJson(students);
        System.out.println("\n=== Students List JSON ===");
        System.out.println(studentsJson);
        
        // Filter high performers
        System.out.println("\n=== High Performers (GPA >= 3.5) ===");
        List<Student> highPerformers = filterHighPerformers(studentsJson, 3.5);
        for (Student student : highPerformers) {
            System.out.println(student);
        }
    }
}
This example demonstrates:
•	External library integration (Gson)
•	Complex object serialization/deserialization
•	Type safety with generics
•	Real-world data processing patterns
Advanced Example: API Integration and Documentation Usage
Let's create a more sophisticated example that demonstrates multiple APIs working together:
src/main/java/org/example/WeatherAnalyzer.java:
package org.example;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.*;
import java.util.stream.Collectors;

/**
 * Analyzes weather data using multiple Java APIs.
 * Demonstrates advanced documentation reading and API integration.
 * 
 * This class shows how to:
 * - Use Collections API for data manipulation
 * - Apply Streams API for data processing
 * - Integrate time-based calculations
 * - Handle edge cases and validation
 */
public class WeatherAnalyzer {
    
    /**
     * Represents a weather observation with date and temperature.
     */
    public static class WeatherObservation {
        private final LocalDate date;
        private final double temperature;
        private final String condition;
        
        public WeatherObservation(LocalDate date, double temperature, String condition) {
            this.date = date;
            this.temperature = temperature;
            this.condition = condition;
        }
        
        public LocalDate getDate() { return date; }
        public double getTemperature() { return temperature; }
        public String getCondition() { return condition; }
        
        @Override
        public String toString() {
            return String.format("%s: %.1f°C (%s)", 
                date.format(DateTimeFormatter.ISO_LOCAL_DATE), 
                temperature, condition);
        }
    }
    
    private final List<WeatherObservation> observations;
    
    /**
     * Creates a new WeatherAnalyzer with the given observations.
     * 
     * @param observations List of weather observations to analyze
     * @throws IllegalArgumentException if observations list is null or empty
     */
    public WeatherAnalyzer(List<WeatherObservation> observations) {
        if (observations == null || observations.isEmpty()) {
            throw new IllegalArgumentException("Observations list cannot be null or empty");
        }
        this.observations = new ArrayList<>(observations);
    }
    
    /**
     * Calculates the average temperature across all observations.
     * Uses the Streams API for efficient calculation.
     * 
     * @return Average temperature in Celsius
     */
    public double calculateAverageTemperature() {
        return observations.stream()
                .mapToDouble(WeatherObservation::getTemperature)
                .average()
                .orElse(0.0);
    }
    
    /**
     * Finds the hottest day in the dataset.
     * 
     * @return Optional containing the hottest observation, or empty if no data
     */
    public Optional<WeatherObservation> findHottestDay() {
        return observations.stream()
                .max(Comparator.comparingDouble(WeatherObservation::getTemperature));
    }
    
    /**
     * Groups observations by weather condition.
     * Demonstrates advanced Collections API usage.
     * 
     * @return Map with condition as key and list of observations as value
     */
    public Map<String, List<WeatherObservation>> groupByCondition() {
        return observations.stream()
                .collect(Collectors.groupingBy(WeatherObservation::getCondition));
    }
    
    /**
     * Finds observations within a temperature range.
     * 
     * @param minTemp Minimum temperature (inclusive)
     * @param maxTemp Maximum temperature (inclusive)
     * @return List of observations within the specified range
     */
    public List<WeatherObservation> findObservationsInRange(double minTemp, double maxTemp) {
        if (minTemp > maxTemp) {
            throw new IllegalArgumentException("Minimum temperature cannot be greater than maximum");
        }
        
        return observations.stream()
                .filter(obs -> obs.getTemperature() >= minTemp && obs.getTemperature() <= maxTemp)
                .collect(Collectors.toList());
    }
    
    /**
     * Generates a comprehensive weather report.
     * 
     * @return Formatted string containing weather analysis
     */
    public String generateReport() {
        StringBuilder report = new StringBuilder();
        report.append("=== Weather Analysis Report ===\n");
        report.append(String.format("Total observations: %d\n", observations.size()));
        report.append(String.format("Average temperature: %.1f°C\n", calculateAverageTemperature()));
        
        Optional<WeatherObservation> hottest = findHottestDay();
        if (hottest.isPresent()) {
            report.append(String.format("Hottest day: %s\n", hottest.get()));
        }
        
        Map<String, List<WeatherObservation>> byCondition = groupByCondition();
        report.append("\nObservations by condition:\n");
        byCondition.forEach((condition, obs) -> 
            report.append(String.format("  %s: %d days\n", condition, obs.size()))
        );
        
        return report.toString();
    }
    
    public static void main(String[] args) {
        // Create sample weather data
        List<WeatherObservation> weatherData = Arrays.asList(
            new WeatherObservation(LocalDate.of(2025, 1, 15), 22.5, "Sunny"),
            new WeatherObservation(LocalDate.of(2025, 1, 16), 18.3, "Cloudy"),
            new WeatherObservation(LocalDate.of(2025, 1, 17), 15.8, "Rainy"),
            new WeatherObservation(LocalDate.of(2025, 1, 18), 25.2, "Sunny"),
            new WeatherObservation(LocalDate.of(2025, 1, 19), 20.1, "Partly Cloudy"),
            new WeatherObservation(LocalDate.of(2025, 1, 20), 12.7, "Rainy"),
            new WeatherObservation(LocalDate.of(2025, 1, 21), 28.4, "Sunny")
        );
        
        WeatherAnalyzer analyzer = new WeatherAnalyzer(weatherData);
        
        // Generate and display report
        System.out.println(analyzer.generateReport());
        
        // Demonstrate specific queries
        System.out.println("=== Comfortable Temperature Range (18-25°C) ===");
        List<WeatherObservation> comfortable = analyzer.findObservationsInRange(18.0, 25.0);
        comfortable.forEach(System.out::println);
    }
}
This advanced example demonstrates:
•	Complex API integration (Time, Collections, Streams)
•	Proper error handling and validation
•	Advanced data processing patterns
•	Professional documentation standards
•	Real-world application structure
Common Pitfalls and Debugging
Typical Mistakes
1. Package-Directory Mismatch
Problem: Package declaration doesn't match directory structure
// File located at: src/main/java/org/example/utils/Helper.java
package org.example.tools;  // Wrong! Should be org.example.utils

public class Helper {
    // Class implementation
}
Solution: Ensure package declaration matches directory path exactly
// File located at: src/main/java/org/example/utils/Helper.java
package org.example.utils;  // Correct!

public class Helper {
    // Class implementation
}
2. Maven Dependency Issues
Problem: Dependencies not refreshing after pom.xml changes
<!-- Added new dependency to pom.xml -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.12.0</version>
</dependency>
Solution: Refresh Maven dependencies in IDE or run mvn clean compile
3. Ignoring JavaDoc Information
Problem: Using methods without understanding their behavior
String text = "Hello,World,Java";
String[] parts = text.split(",");  // What does split() actually do?
// Student assumes it will handle all edge cases
Solution: Always read JavaDoc before using unfamiliar methods
String text = "Hello,World,Java";
// From JavaDoc: split(String regex) splits around matches of regex
// Returns array of strings, may include empty strings
String[] parts = text.split(",");
System.out.println(Arrays.toString(parts)); // [Hello, World, Java]
4. Improper Import Usage
Problem: Using wildcard imports unnecessarily
import java.util.*;  // Imports everything from java.util
import java.time.*;  // Imports everything from java.time
import java.io.*;    // Imports everything from java.io

public class Example {
    // Only uses ArrayList and HashMap
}
Solution: Use specific imports for clarity
import java.util.ArrayList;
import java.util.HashMap;

public class Example {
    // Clear what classes are being used
}
Error Messages and Solutions
"package does not exist"
This indicates either:
1.	Missing dependency in pom.xml
2.	Incorrect import statement
3.	Package name typo
Solution: Verify package name in documentation and check dependencies
"cannot find symbol"
This typically means:
1.	Typo in method or class name
2.	Missing import statement
3.	Method doesn't exist in the class
Solution: Check JavaDoc for correct method names and signatures
"class file for X not found"
This indicates:
1.	Missing Maven dependency
2.	Incorrect version specification
3.	Need to refresh dependencies
Solution: Verify pom.xml and run mvn clean compile
Best Practices
1.	Always read JavaDoc: Before using any unfamiliar method or class
2.	Use specific imports: Avoid wildcard imports except for static imports
3.	Follow naming conventions: Use reverse domain names for packages
4.	Document your code: Write JavaDoc for public methods and classes
5.	Validate inputs: Check for null values and invalid parameters
6.	Use appropriate data structures: Choose the right tool for the job
Practice and Application
Worked Problems
Problem 1: Setting Up a Text Processing Project
Create a Maven project that processes text files and counts word frequencies.
Solution Structure:
text-processor/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── org/
                └── example/
                    ├── TextProcessor.java
                    └── WordCounter.java
pom.xml:
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <groupId>org.example</groupId>
    <artifactId>text-processor</artifactId>
    <version>1.0-SNAPSHOT</version>
    
    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>
</project>
TextProcessor.java:
package org.example;

import java.util.*;
import java.util.stream.Collectors;

/**
 * Processes text and analyzes word frequencies.
 * Demonstrates proper documentation and API usage.
 */
public class TextProcessor {
    
    /**
     * Counts word frequencies in the given text.
     * 
     * @param text The text to analyze
     * @return Map with words as keys and frequencies as values
     */
    public static Map<String, Long> countWordFrequencies(String text) {
        if (text == null || text.trim().isEmpty()) {
            return new HashMap<>();
        }
        
        return Arrays.stream(text.toLowerCase().split("\\s+"))
                .filter(word -> !word.isEmpty())
                .collect(Collectors.groupingBy(
                    word -> word.replaceAll("[^a-zA-Z]", ""),
                    Collectors.counting()
                ));
    }
    
    /**
     * Finds the most common words in the text.
     * 
     * @param text The text to analyze
     * @param count Number of top words to return
     * @return List of most common words
     */
    public static List<String> findMostCommonWords(String text, int count) {
        Map<String, Long> frequencies = countWordFrequencies(text);
        
        return frequencies.entrySet().stream()
                .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
                .limit(count)
                .map(Map.Entry::getKey)
                .collect(Collectors.toList());
    }
    
    public static void main(String[] args) {
        String sampleText = "Java is a programming language. " +
                           "Java is object-oriented. " +
                           "Programming in Java is fun.";
        
        System.out.println("=== Word Frequency Analysis ===");
        Map<String, Long> frequencies = countWordFrequencies(sampleText);
        frequencies.forEach((word, count) -> 
            System.out.println(word + ": " + count)
        );
        
        System.out.println("\n=== Top 3 Most Common Words ===");
        List<String> topWords = findMostCommonWords(sampleText, 3);
        topWords.forEach(System.out::println);
    }
}
Problem 2: API Integration with Time Calculations
Create a project that calculates business days between dates.
Solution:
package org.example;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.temporal.ChronoUnit;
import java.util.ArrayList;
import java.util.List;

/**
 * Calculates business days between dates, excluding weekends.
 * Demonstrates advanced use of Java Time API.
 */
public class BusinessDayCalculator {
    
    /**
     * Calculates business days between two dates (excluding weekends).
     * 
     * @param startDate Start date in YYYY-MM-DD format
     * @param endDate End date in YYYY-MM-DD format
     * @return Number of business days between the dates
     */
    public static long calculateBusinessDays(String startDate, String endDate) {
        LocalDate start = LocalDate.parse(startDate);
        LocalDate end = LocalDate.parse(endDate);
        
        if (start.isAfter(end))


Chapter 6 Completion - Working with Code
Business Day Calculator (Continued)
public static long calculateBusinessDays(String startDate, String endDate) {
    LocalDate start = LocalDate.parse(startDate);
    LocalDate end = LocalDate.parse(endDate);
    
    if (start.isAfter(end)) {
        throw new IllegalArgumentException("Start date must be before or equal to end date");
    }
    
    long businessDays = 0;
    LocalDate current = start;
    
    while (!current.isAfter(end)) {
        DayOfWeek dayOfWeek = current.getDayOfWeek();
        if (dayOfWeek != DayOfWeek.SATURDAY && dayOfWeek != DayOfWeek.SUNDAY) {
            businessDays++;
        }
        current = current.plusDays(1);
    }
    
    return businessDays;
}

/**
 * Gets all business days between two dates.
 * 
 * @param startDate Start date in YYYY-MM-DD format
 * @param endDate End date in YYYY-MM-DD format
 * @return List of business days between the dates
 */
public static List<LocalDate> getBusinessDaysList(String startDate, String endDate) {
    LocalDate start = LocalDate.parse(startDate);
    LocalDate end = LocalDate.parse(endDate);
    List<LocalDate> businessDays = new ArrayList<>();
    
    LocalDate current = start;
    while (!current.isAfter(end)) {
        DayOfWeek dayOfWeek = current.getDayOfWeek();
        if (dayOfWeek != DayOfWeek.SATURDAY && dayOfWeek != DayOfWeek.SUNDAY) {
            businessDays.add(current);
        }
        current = current.plusDays(1);
    }
    
    return businessDays;
}

/**
 * Adds business days to a given date.
 * 
 * @param startDate Starting date in YYYY-MM-DD format
 * @param businessDaysToAdd Number of business days to add
 * @return The resulting date after adding business days
 */
public static LocalDate addBusinessDays(String startDate, int businessDaysToAdd) {
    LocalDate current = LocalDate.parse(startDate);
    int daysAdded = 0;
    
    while (daysAdded < businessDaysToAdd) {
        current = current.plusDays(1);
        DayOfWeek dayOfWeek = current.getDayOfWeek();
        if (dayOfWeek != DayOfWeek.SATURDAY && dayOfWeek != DayOfWeek.SUNDAY) {
            daysAdded++;
        }
    }
    
    return current;
}

public static void main(String[] args) {
    String projectStart = "2025-01-15";
    String projectEnd = "2025-01-31";
    
    System.out.println("=== Business Day Analysis ===");
    System.out.println("Project Start: " + projectStart);
    System.out.println("Project End: " + projectEnd);
    
    long businessDays = calculateBusinessDays(projectStart, projectEnd);
    System.out.println("Total business days: " + businessDays);
    
    System.out.println("\n=== Business Days List ===");
    List<LocalDate> businessDaysList = getBusinessDaysList(projectStart, projectEnd);
    businessDaysList.forEach(date -> 
        System.out.println(date.format(DateTimeFormatter.ofPattern("yyyy-MM-dd (EEEE)")))
    );
    
    System.out.println("\n=== Adding Business Days ===");
    LocalDate futureDate = addBusinessDays(projectStart, 10);
    System.out.println("10 business days after " + projectStart + ": " + futureDate);
}
Chapter Summary
This chapter introduced essential skills for professional Java development:
Key Concepts Covered
1.	Maven Project Structure: Understanding the standard directory layout and how it enables automated build processes
2.	Package Organization: Using Java's package system to organize code and prevent naming conflicts
3.	Dependency Management: Integrating external libraries through Maven's dependency system
4.	Documentation Integration: Leveraging JavaDoc to understand unfamiliar APIs and methods
5.	Professional Development Practices: Following conventions that enable collaboration and maintainability
Skills Developed
•	Project Setup: Creating well-structured Maven projects with proper configuration
•	API Integration: Working with multiple Java APIs (Collections, Streams, Time) simultaneously
•	Documentation Reading: Using JavaDoc effectively to understand and implement unfamiliar functionality
•	Error Handling: Implementing proper validation and exception handling
•	Code Organization: Structuring code for readability and maintainability
Real-World Applications
The techniques covered in this chapter are fundamental to professional software development:
•	Team Collaboration: Standardized project structures enable teams to work together effectively
•	Code Reuse: Understanding how to integrate existing libraries saves development time
•	Maintenance: Well-documented code with clear structure is easier to maintain and extend
•	Quality Assurance: Proper error handling and validation improve software reliability
Next Steps
With these foundational skills, you're prepared to:
1.	Explore Advanced APIs: Dive deeper into specialized Java libraries and frameworks
2.	Build Complex Applications: Create multi-module projects with multiple dependencies
3.	Contribute to Open Source: Understand and contribute to existing Java projects
4.	Professional Development: Apply these skills in real-world software development environments
The ability to quickly understand unfamiliar code, integrate external libraries, and navigate complex projects distinguishes professional developers from beginners. These skills become more valuable as you work on larger, more complex applications where reading and understanding existing code is often more important than writing new code from scratch.
Practice Exercises
1.	Create a Library Management System: Set up a Maven project that manages books, authors, and borrowers using appropriate data structures and external libraries for JSON processing.
2.	Build a Weather Data Analyzer: Integrate multiple APIs to process weather data, calculate statistics, and generate reports with proper error handling and documentation.
3.	Develop a Personal Finance Tracker: Create a project that processes financial transactions, categorizes expenses, and generates monthly reports using the Java Time API and Collections framework.
Each exercise should demonstrate proper Maven setup, package organization, external library integration, and comprehensive JavaDoc documentation.


