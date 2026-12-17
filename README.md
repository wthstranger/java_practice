# ☕ Advanced Java Practice & Learning Repository

A structured Java practice repository containing **60 programming
challenges**, concept explanations, DSA exercises, and real-world
project ideas. It is designed to help learners strengthen Java
fundamentals, object-oriented programming, advanced Java, collections,
problem-solving, and secure application development.

> **Goal:** Solve all 60 questions, understand the concepts behind each
> solution, and build at least three practical projects.

------------------------------------------------------------------------

## 📚 Table of Contents

-   [Repository Roadmap](#-repository-roadmap)
-   [How to Use This Repository](#-how-to-use-this-repository)
-   [Level 1: Core Java](#-level-1-core-java-basic--intermediate)
-   [Level 2: Object-Oriented
    Programming](#-level-2-object-oriented-programming)
-   [Level 3: Advanced Core Java](#-level-3-advanced-core-java)
-   [Level 4: Java Collections
    Framework](#-level-4-java-collections-framework)
-   [Level 5: Data Structures and
    Algorithms](#-level-5-data-structures-and-algorithms-dsa)
-   [Level 6: Advanced Java and Real-World
    Development](#-level-6-advanced-java-and-real-world-development)
-   [Practical Projects](#-7-practical-java-projects)
-   [Daily Practice Plan](#-recommended-daily-practice-plan)
-   [Java for
    Cybersecurity](#-java-topics-to-prioritize-for-cybersecurity)
-   [Suggested Repository Structure](#-suggested-repository-structure)
-   [Progress Tracker](#-progress-tracker)
-   [Contributing](#-contributing)

------------------------------------------------------------------------

## 🗺️ Repository Roadmap

  -------------------------------------------------------------------------
  Level            Area                         Questions Main skills
  ---------------- ---------------- --------------------- -----------------
  1                Core Java                        1--10 Strings, arrays,
                                                          loops, logic

  2                OOP                             11--20 Classes,
                                                          inheritance,
                                                          abstraction,
                                                          polymorphism

  3                Advanced Core                   21--30 Exceptions,
                   Java                                   threads,
                                                          generics,
                                                          comparators

  4                Collections                     31--40 Lists, sets,
                   Framework                              maps, streams

  5                DSA                             41--50 Searching,
                                                          sorting, linked
                                                          lists, trees

  6                Advanced Java                   51--60 JDBC, networking,
                                                          APIs,
                                                          authentication,
                                                          encryption
  -------------------------------------------------------------------------

## 🧭 How to Use This Repository

1.  Read the explanation before writing code.
2.  Try to solve each problem without copying a solution.
3.  Write clean, reusable Java code and use meaningful names.
4.  Test normal inputs, edge cases, and invalid inputs.
5.  Note the time and space complexity for algorithmic problems.
6.  Commit your work regularly with clear Git commit messages.
7.  For security-related exercises, test only in systems and
    environments you own or are explicitly authorized to assess.

**Recommended environment:** JDK 17 or later, IntelliJ IDEA / Eclipse /
VS Code, and Git. Some advanced exercises require MySQL, Maven or
Gradle, and Spring Boot.

------------------------------------------------------------------------

# 🟢 Level 1: Core Java (Basic--Intermediate)

Focus: variables, conditions, loops, strings, arrays, methods, and basic
problem-solving.

### 1. Reverse a String

**Task:** Reverse a string without using built-in reverse methods.\
**Explanation:** Build the reversed result by traversing the input from
its last character to its first. This develops string indexing and loop
control. Consider empty strings and strings containing spaces.

### 2. Check a Palindrome

**Task:** Determine whether a string reads the same forward and
backward.\
**Explanation:** Compare characters from the beginning and end, moving
toward the center. Decide whether comparison should be case-sensitive
and whether spaces or punctuation should be ignored.

### 3. Find the Second-Largest Element

**Task:** Find the second-largest distinct value in an array.\
**Explanation:** Track the largest and second-largest values in one
pass. Handle arrays with fewer than two distinct values and avoid
sorting if you want an efficient solution.

### 4. Character Frequency

**Task:** Count how many times each character appears in a string.\
**Explanation:** Use a map where each character is a key and its count
is the value. Consider uppercase/lowercase handling and spaces.

### 5. Remove Duplicate Array Elements

**Task:** Return an array containing each value only once.\
**Explanation:** A set can track values already encountered. If
preserving original order matters, use an insertion-ordered set or an
explicit output list.

### 6. Find the Missing Number

**Task:** Given numbers from 1 to N with one number missing, find the
missing value.\
**Explanation:** Compare the expected total with the sum of the supplied
values, or use XOR. Be mindful of integer overflow and validate the
input assumptions.

### 7. Check Anagrams

**Task:** Determine whether two strings contain the same characters with
the same frequencies.\
**Explanation:** Normalize the strings if required, then compare
character counts. Sorting both strings is another approach. Clarify how
spaces and letter case should be treated.

### 8. Find Duplicate Characters

**Task:** Display characters that occur more than once in a string.\
**Explanation:** Count character occurrences using a map, then report
entries whose count is greater than one.

### 9. Sort an Array Manually

**Task:** Sort an array without built-in sorting methods.\
**Explanation:** Implement a sorting algorithm such as bubble sort,
selection sort, or insertion sort. Compare their time complexity and
behavior on already sorted data.

### 10. First Non-Repeating Character

**Task:** Find the first character that appears exactly once.\
**Explanation:** Count all characters, then scan the original string in
order and return the first character with a count of one. Return a clear
result when no such character exists.

------------------------------------------------------------------------

# 🟡 Level 2: Object-Oriented Programming

Focus: classes, objects, constructors, encapsulation, inheritance,
abstraction, interfaces, and polymorphism.

### 11. Bank Account Using Encapsulation

**Task:** Create a bank account with deposit, withdrawal, and
balance-check operations.\
**Explanation:** Keep the balance private and expose controlled public
methods. Validate deposits and withdrawals so outside code cannot
directly set an invalid balance.

### 12. Method Overloading and Overriding

**Task:** Demonstrate both forms of method polymorphism.\
**Explanation:** Overloading uses the same method name with different
parameter lists in one class. Overriding provides a subclass-specific
implementation of an inherited method with a compatible signature.

### 13. Abstract Vehicle Class

**Task:** Create an abstract `Vehicle` class and implement it in `Car`
and `Bike`.\
**Explanation:** Put shared state or behavior in the abstract parent and
require subclasses to implement abstract operations. This demonstrates
abstraction and code reuse.

### 14. Multiple Inheritance with Interfaces

**Task:** Create a class that implements more than one interface.\
**Explanation:** Java classes cannot extend multiple classes, but a
class can implement multiple interfaces. Define separate capabilities
and combine them in one implementation.

### 15. Student Management System

**Task:** Create classes to add, view, update, and remove student
records.\
**Explanation:** Model a student with fields such as ID, name, and
marks. Separate data representation from operations that manage the
collection of students.

### 16. Runtime Polymorphism

**Task:** Demonstrate runtime polymorphism with a practical example.\
**Explanation:** Store subclass objects in a superclass reference and
call an overridden method. The actual object type determines which
implementation runs.

### 17. Constructor Chaining

**Task:** Demonstrate constructor calls using `this()` and `super()`.\
**Explanation:** `this()` calls another constructor in the same class,
while `super()` invokes a parent-class constructor. Understand
constructor execution order and the rule that either call must be first
in its constructor.

### 18. Employee Salary System

**Task:** Create employee types with different salary calculations.\
**Explanation:** Put common employee information in a base class and
specialize salary behavior in subclasses. Consider whether composition
or interfaces would make the design more flexible.

### 19. Payment System Using Interfaces

**Task:** Design a payment interface with multiple payment
implementations.\
**Explanation:** Define a common payment contract and implement it for
different payment methods. Client code should depend on the interface
rather than a particular implementation.

### 20. Abstraction vs Encapsulation

**Task:** Write code that demonstrates both concepts and explains their
differences.\
**Explanation:** Abstraction focuses on exposing essential behavior
while hiding implementation details. Encapsulation protects an object's
internal state by controlling access to it.

------------------------------------------------------------------------

# 🟠 Level 3: Advanced Core Java

Focus: exception handling, multithreading, synchronization, generics,
and comparison logic.

### 21. Custom Insufficient-Balance Exception

**Task:** Create a custom exception raised when a withdrawal exceeds the
available balance.\
**Explanation:** Extend an appropriate exception class and throw it from
the withdrawal operation. Decide whether the exception should be checked
or unchecked and handle it at the calling level.

### 22. Checked vs Unchecked Exceptions

**Task:** Write examples of both exception categories.\
**Explanation:** Checked exceptions must be caught or declared by the
method. Unchecked exceptions are subclasses of `RuntimeException` and do
not have that compile-time requirement.

### 23. Create Threads with the Thread Class

**Task:** Run multiple independent tasks using subclasses of `Thread`.\
**Explanation:** Override `run()` with the task and call `start()` to
schedule a new thread. Calling `run()` directly does not start a
separate thread.

### 24. Multithreading with Runnable

**Task:** Run a task by implementing `Runnable`.\
**Explanation:** Keep the task separate from the thread object. This is
generally more flexible than extending `Thread`, because the class
remains free to extend another class.

### 25. Synchronize a Bank Account

**Task:** Let multiple threads access a shared account safely.\
**Explanation:** Protect critical sections so concurrent withdrawals and
deposits do not produce inconsistent results. Test race conditions and
understand the role of locks.

### 26. Producer--Consumer with wait() and notify()

**Task:** Coordinate producer and consumer threads using a shared
buffer.\
**Explanation:** The producer waits when the buffer is full and the
consumer waits when it is empty. Guard shared state with synchronization
and use condition-checking loops around `wait()`.

### 27. Sort Employees with Comparator

**Task:** Sort employee objects by salary, name, or ID.\
**Explanation:** Implement a `Comparator<Employee>` to define ordering
outside the employee class. Try ascending and descending order and
handle equal values.

### 28. Word Frequency with HashMap

**Task:** Count the occurrences of each word in a paragraph.\
**Explanation:** Split or tokenize the text, normalize words if
required, and update a map for each token. Decide how punctuation and
case should be handled.

### 29. ArrayList vs LinkedList

**Task:** Demonstrate common operations and compare the two list
implementations.\
**Explanation:** Compare indexed access, insertion, deletion, and
iteration. Choose based on the access patterns rather than assuming one
is always faster.

### 30. Custom Generic Class

**Task:** Create a reusable class that works with different data types.\
**Explanation:** Use a type parameter such as `<T>` so the compiler can
enforce type safety. Try storing strings, integers, or custom objects
without duplicating the class.

------------------------------------------------------------------------

# 🔵 Level 4: Java Collections Framework

Focus: List, Set, Map, queues, ordering, duplicate handling, and
Streams.

### 31. Find Duplicates with HashSet

**Task:** Identify duplicate values in a collection.\
**Explanation:** Add each value to a set. If `add()` returns false, the
value was already present. Remember that a regular `HashSet` does not
guarantee iteration order.

### 32. Sort HashMap Entries by Value

**Task:** Display map entries ordered by their values.\
**Explanation:** Convert the entry set into a list and sort it with a
comparator. Decide how ties should be handled and whether the output
should be ascending or descending.

### 33. Implement a Stack with ArrayList

**Task:** Support push, pop, peek, and empty-check operations.\
**Explanation:** Treat the end of the list as the top of the stack.
Handle attempts to pop or peek when the stack is empty.

### 34. Implement a Queue with LinkedList

**Task:** Support enqueue, dequeue, peek, and empty-check operations.\
**Explanation:** Add elements at the tail and remove them from the head.
You can also explore the `Queue` interface and `ArrayDeque`.

### 35. Intersection of Two Arrays

**Task:** Find values present in both arrays.\
**Explanation:** Store values from one array in a set and check the
second array against it. Clarify whether the result should contain
unique values or preserve duplicate counts.

### 36. Student Ranking with TreeMap

**Task:** Store and display student records in sorted-key order.\
**Explanation:** A `TreeMap` maintains keys in sorted order. Choose a
key that represents the ranking rule and decide how to handle students
with equal scores.

### 37. Remove Duplicate Objects

**Task:** Remove duplicate employee or student objects from an
`ArrayList`.\
**Explanation:** Define what makes two objects equal by implementing
`equals()` and `hashCode()` consistently. Then use a set or another
suitable approach.

### 38. LRU Cache with LinkedHashMap

**Task:** Build a least-recently-used cache with a fixed capacity.\
**Explanation:** Use access ordering so recently accessed entries move
to the end. Remove the least-recently-used entry when the capacity is
exceeded.

### 39. Group Employees with Streams

**Task:** Group employees by department.\
**Explanation:** Use the Stream API and `Collectors.groupingBy()` to
create a map from department to employee list. Consider null or missing
department values.

### 40. Highest-Paid Employee with Streams

**Task:** Find the employee with the maximum salary.\
**Explanation:** Stream over the employee collection and use a maximum
operation with a salary comparator. Handle the case where the collection
is empty.

------------------------------------------------------------------------

# 🟣 Level 5: Data Structures and Algorithms (DSA)

Focus: algorithm design, time and space complexity, linked lists,
stacks, queues, and trees.

### 41. Binary Search

**Task:** Find a target in a sorted array.\
**Explanation:** Repeatedly inspect the middle element and discard the
half that cannot contain the target. Binary search requires sorted input
and runs in O(log n) time.

### 42. Bubble, Selection, and Insertion Sort

**Task:** Implement and compare three elementary sorting algorithms.\
**Explanation:** Bubble sort swaps adjacent out-of-order elements;
selection sort repeatedly selects the smallest remaining element;
insertion sort inserts each item into the sorted portion. Compare time
complexity and stability.

### 43. Reverse a Linked List

**Task:** Reverse the links of a singly linked list.\
**Explanation:** Iterate through the nodes while maintaining previous,
current, and next references. Ensure the final node becomes the new
head.

### 44. Detect a Linked-List Cycle

**Task:** Determine whether a linked list contains a cycle.\
**Explanation:** Use Floyd's slow-and-fast pointer technique. If the
pointers meet, a cycle exists; if the fast pointer reaches the end,
there is no cycle.

### 45. Stack Using Two Queues

**Task:** Implement stack behavior using two queue data structures.\
**Explanation:** A stack is last-in, first-out, while a queue is
first-in, first-out. Choose whether push or pop should be the more
expensive operation and explain the trade-off.

### 46. Queue Using Two Stacks

**Task:** Implement queue behavior using two stacks.\
**Explanation:** Use one stack for incoming elements and another for
outgoing elements. Transfer elements only when the outgoing stack is
empty to preserve FIFO order.

### 47. Maximum Subarray Sum

**Task:** Find the contiguous subarray with the largest sum.\
**Explanation:** Use Kadane's algorithm to track the best subarray
ending at the current position and the best overall result. Test arrays
containing all negative values.

### 48. Two Sum

**Task:** Find two array values whose sum equals a target.\
**Explanation:** Use a hash map to remember previously seen values and
check whether the complement has appeared. Clarify whether you need
values or indices and whether an element can be reused.

### 49. Binary Search Tree

**Task:** Implement insertion, searching, and traversal in a binary
search tree.\
**Explanation:** Values smaller than a node are placed in its left
subtree and larger values in its right subtree, subject to your
duplicate-value policy. Explore inorder, preorder, and postorder
traversals.

### 50. Lowest Common Ancestor

**Task:** Find the lowest common ancestor of two nodes in a binary
tree.\
**Explanation:** The answer is the deepest node that is an ancestor of
both target nodes. Define what should happen if one or both target nodes
are absent.

------------------------------------------------------------------------

# 🔴 Level 6: Advanced Java and Real-World Development

Focus: JDBC, networking, APIs, authentication, secure coding, and
application architecture.

### 51. Multithreaded File Downloader

**Task:** Create a downloader that can download file parts
concurrently.\
**Explanation:** Divide a supported download into ranges, download them
using worker threads, and combine the parts safely. Handle failed
requests, retries, cancellation, and servers that do not support range
requests.

### 52. JDBC Login and Registration

**Task:** Build a database-backed registration and login application.\
**Explanation:** Connect Java to a relational database using JDBC. Use
prepared statements, validate inputs, and store passwords using a
purpose-built password hashing algorithm rather than plaintext or
reversible encryption.

### 53. JDBC and MySQL CRUD Application

**Task:** Implement create, read, update, and delete operations.\
**Explanation:** Create a database connection layer and use prepared
statements for SQL operations. Close resources reliably, preferably with
try-with-resources, and handle database errors.

### 54. Secure Password Storage

**Task:** Store and verify passwords securely.\
**Explanation:** Use a password-hashing algorithm designed for
passwords, such as Argon2id, bcrypt, or PBKDF2, with a unique salt and
appropriate work factor. Do not store plaintext passwords or use fast
general-purpose hashes such as plain SHA-256 for password storage.

### 55. JWT-Based Authentication

**Task:** Create an authentication flow that issues and validates JSON
Web Tokens.\
**Explanation:** After successful authentication, issue a signed token
with appropriate claims and expiration. Validate signature, issuer,
audience, and expiry; do not put secrets in token payloads.

### 56. REST API with Spring Boot

**Task:** Build an API with endpoints for a resource such as students or
employees.\
**Explanation:** Use controllers for HTTP requests, services for
business logic, and repositories for data access. Return appropriate
HTTP status codes and validate request data.

### 57. Role-Based Authorization

**Task:** Restrict application features based on user roles.\
**Explanation:** Authentication establishes who the user is;
authorization determines what the user may do. Enforce access checks on
the server, not only by hiding buttons in the user interface.

### 58. Socket-Based Chat Application

**Task:** Build a client-server chat application using Java sockets.\
**Explanation:** The server accepts client connections and exchanges
messages over sockets. Consider concurrent clients, message framing,
disconnections, input validation, and secure transport for real
deployments.

### 59. Multithreaded Server-Client Application

**Task:** Allow a server to handle multiple clients at the same time.\
**Explanation:** Assign client handling to worker threads or an executor
service. Manage shared state safely and consider resource limits,
timeouts, and graceful shutdown.

### 60. Encrypted File Storage

**Task:** Create an application that encrypts files before storing them
and decrypts them when authorized.\
**Explanation:** Use authenticated encryption such as AES-GCM, generate
a unique nonce for each encryption with a given key, and manage keys
securely. Avoid hard-coded keys and verify authentication before
accepting decrypted data.

------------------------------------------------------------------------

## 🚀 7 Practical Java Projects

  ------------------------------------------------------------------------
                           No. Project               Concepts and features
  ---------------------------- --------------------- ---------------------
                             1 Banking Management    OOP, encapsulation,
                               System                collections,
                                                     transactions

                             2 Student Management    JDBC, MySQL, CRUD,
                               System                validation

                             3 Secure Chat           Socket programming,
                               Application           concurrency, secure
                                                     communication

                             4 Password Manager      Password hashing,
                                                     encryption, secure
                                                     key handling

                             5 File Encryption Tool  AES-GCM, file
                                                     handling, key
                                                     management

                             6 Employee Management   Spring Boot, REST,
                               API                   database integration

                             7 Authentication System Login, JWT, roles,
                                                     Spring Security
  ------------------------------------------------------------------------

**Suggested project progression:** Start with the Banking Management
System, then build the JDBC Student Management System, and finally
develop either the Secure Chat Application or the Employee Management
API.

------------------------------------------------------------------------

## ⏱️ Recommended Daily Practice Plan

  Time     Activity
  -------- -------------------------------
  1 hour   Core Java concepts and coding
  1 hour   OOP and Advanced Java
  1 hour   DSA problem-solving
  1 hour   Practical project development

Try to maintain this routine consistently. Spend more time debugging and
understanding your code than simply copying solutions.

## 🔐 Java Topics to Prioritize for Cybersecurity

These topics are useful for understanding secure application development
and building security-focused tools:

1.  **Java Socket Programming** --- client-server communication and
    network programming.
2.  **Multithreading** --- concurrent task execution and server-side
    programming.
3.  **File Handling** --- reading, writing, and processing files safely.
4.  **Exception Handling** --- managing failures without exposing
    sensitive details.
5.  **Collections Framework** --- organizing and processing application
    data.
6.  **JDBC and SQL** --- database access and prevention of SQL injection
    using prepared statements.
7.  **Cryptography (AES and RSA)** --- encryption concepts and secure
    data handling.
8.  **HTTP Requests and REST APIs** --- understanding how applications
    communicate.
9.  **Secure Authentication** --- password hashing, session handling,
    and token validation.
10. **Spring Security** --- authentication and authorization in Java
    applications.

> Practice security testing only on your own applications, intentionally
> vulnerable labs, or systems for which you have explicit permission.

------------------------------------------------------------------------

## 📁 Suggested Repository Structure

``` text
advanced-java-practice/
│
├── README.md
│
├── level-01-core-java/
│   ├── Q01-ReverseString/
│   ├── Q02-Palindrome/
│   └── ...
│
├── level-02-oop/
│   ├── Q11-BankAccount/
│   └── ...
│
├── level-03-advanced-core-java/
│   └── ...
│
├── level-04-collections/
│   └── ...
│
├── level-05-dsa/
│   └── ...
│
├── level-06-advanced-java/
│   └── ...
│
└── projects/
    ├── banking-management-system/
    ├── student-management-system/
    └── secure-chat-application/
```

For each question, consider including: - `Main.java` --- runnable
example or entry point. - `README.md` --- approach, explanation, and
sample input/output. - `notes.md` --- complexity, edge cases, and
lessons learned, where useful.

------------------------------------------------------------------------

## ✅ Progress Tracker

Mark each question as complete when you have written, run, and tested
your own solution.

### Level 1 --- Core Java

-   [ ] Q01 Reverse a String
-   [ ] Q02 Palindrome
-   [ ] Q03 Second-Largest Element
-   [ ] Q04 Character Frequency
-   [ ] Q05 Remove Duplicates
-   [ ] Q06 Missing Number
-   [ ] Q07 Anagrams
-   [ ] Q08 Duplicate Characters
-   [ ] Q09 Manual Array Sorting
-   [ ] Q10 First Non-Repeating Character

### Level 2 --- OOP

-   [ ] Q11 Bank Account
-   [ ] Q12 Overloading and Overriding
-   [ ] Q13 Abstract Vehicle
-   [ ] Q14 Multiple Inheritance with Interfaces
-   [ ] Q15 Student Management
-   [ ] Q16 Runtime Polymorphism
-   [ ] Q17 Constructor Chaining
-   [ ] Q18 Employee Salary System
-   [ ] Q19 Payment Interface
-   [ ] Q20 Abstraction vs Encapsulation

### Level 3 --- Advanced Core Java

-   [ ] Q21 Custom Exception
-   [ ] Q22 Checked and Unchecked Exceptions
-   [ ] Q23 Thread Class
-   [ ] Q24 Runnable Interface
-   [ ] Q25 Synchronization
-   [ ] Q26 Producer--Consumer
-   [ ] Q27 Comparator
-   [ ] Q28 Word Frequency
-   [ ] Q29 ArrayList vs LinkedList
-   [ ] Q30 Generics

### Level 4 --- Collections

-   [ ] Q31 HashSet Duplicates
-   [ ] Q32 Sort HashMap by Value
-   [ ] Q33 Stack with ArrayList
-   [ ] Q34 Queue with LinkedList
-   [ ] Q35 Array Intersection
-   [ ] Q36 TreeMap Ranking
-   [ ] Q37 Duplicate Objects
-   [ ] Q38 LRU Cache
-   [ ] Q39 Grouping with Streams
-   [ ] Q40 Highest-Paid Employee

### Level 5 --- DSA

-   [ ] Q41 Binary Search
-   [ ] Q42 Sorting Algorithms
-   [ ] Q43 Reverse Linked List
-   [ ] Q44 Cycle Detection
-   [ ] Q45 Stack with Two Queues
-   [ ] Q46 Queue with Two Stacks
-   [ ] Q47 Kadane's Algorithm
-   [ ] Q48 Two Sum
-   [ ] Q49 Binary Search Tree
-   [ ] Q50 Lowest Common Ancestor

### Level 6 --- Advanced Java

-   [ ] Q51 Multithreaded Downloader
-   [ ] Q52 JDBC Login and Registration
-   [ ] Q53 JDBC CRUD
-   [ ] Q54 Secure Password Storage
-   [ ] Q55 JWT Authentication
-   [ ] Q56 Spring Boot REST API
-   [ ] Q57 Role-Based Authorization
-   [ ] Q58 Socket Chat Application
-   [ ] Q59 Multithreaded Server
-   [ ] Q60 Encrypted File Storage

### Projects

-   [ ] Banking Management System
-   [ ] Student Management System
-   [ ] Secure Chat Application
-   [ ] Password Manager
-   [ ] File Encryption Tool
-   [ ] Employee Management API
-   [ ] Authentication System

------------------------------------------------------------------------

## 🤝 Contributing

Contributions and improvements are welcome.

1.  Fork this repository.
2.  Create a branch for your changes.
3.  Add a solution with a clear explanation and test cases.
4.  Check that your code compiles and runs.
5.  Submit a pull request describing your changes.

Please keep solutions readable, explain important logic, and mention
time and space complexity for DSA problems.

------------------------------------------------------------------------

## ⭐ Support

If this repository helps you practice Java, consider giving it a **star
⭐** and sharing it with other learners.


## 👨‍💻 Contributor

### Gopi Kumar

**Software Engineering | App Developer | Cybersecurity Enthusiast**

Passionate about software development, mobile application development, and cybersecurity. Interested in building secure, scalable, and user-friendly applications while continuously exploring new technologies.

- 💻 Software Engineering
- 📱 App Development
- 🔐 Cybersecurity & Ethical Hacking
- 🚀 Continuous Learning & Development

### Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Gopi%20Kumar-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/gopi-kumar-612a2b294/)

---
⭐ If you find this repository helpful, don't forget to star it!

**Keep learning, keep coding, and build something useful every day!**

------------------------------------------------------------------------

*This repository is a learning resource. The explanations describe the
expected approach and concepts; learners should implement, test, and
document their own solutions.*
