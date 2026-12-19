

 #### ############################ JAVA

## what is wrapper
A wrapper class in Java is a class whose object wraps or contains a primitive data type. It provides a way to use primitive data types (int, char, double, etc.) as objects.
Java is an object-oriented language, but primitives are not objects. Wrapper classes bridge this gap.

The Wrapper Class Mapping
Each of the eight primitive types has a corresponding wrapper class located in the java.lang package:

Primitive Type	Wrapper Class
int	Integer [1]
char	Character [1]
double	Double [1]
boolean	Boolean [1]
byte	Byte [1]
short	Short [1]
long	Long [1]
float	Float [1]


Why Do We Need Wrapper Classes?

• Java Collections: Frameworks like ArrayList, HashSet, or HashMap cannot store primitives. They require objects.java
// Invalid: ArrayList<int> list = new ArrayList<>();
ArrayList<Integer> list = new ArrayList<>(); // Valid


• Utility Methods: They provide built-in methods for conversion, parsing, and data manipulation (like Integer.parseInt() or Character.isDigit()).

• Null Values: Primitives must always have a value (e.g., int defaults to 0). Wrapper objects can be null, which is useful in databases to represent a missing value.

Autoboxing and Unboxing
Java automatically converts between primitives and their wrapper objects behind the scenes:

• Autoboxing: Automatic conversion of a primitive type into its corresponding wrapper class object.java
int num = 5;
Integer wrappedNum = num; // Autoboxing


• Unboxing: Automatic conversion of a wrapper class object back into its corresponding primitive type.java
Integer wrappedNum = 10;
int num = wrappedNum; // Unboxing

## The number is power of 2 only if it have only 1 set bit eg.- 1000=8;

n       = 1100
n - 1   = 1011  //// n-1 = reverse all bits including first set bit from the right eg. = 1000 => n-1 = 0111
AND     = 1000


## Check whether a particular bit is set
To check bit position k, counting from position 0 on the right:
(n & (1 << k)) != 0

// Toggle the bit
number ^= (1 << position); 


## Linked List 
LinkedList<Integer> list = new LinkedList<>();

list.add(10);
list.add(20);
list.addFirst(5);
list.addLast(30);

System.out.println(list);

### List 
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);
list.remove(0);
list.set(1, 50);

System.out.println(list);

## Stack 
import java.util.Stack;
Stack<Integer> stack = new Stack<>();
stack.push(10);
stack.push(20);
stack.push(30);
System.out.println(stack.pop());
System.out.println(stack.peek());
System.out.println(stack.size());

## Queue 
import java.util.Queue;
import java.util.LinkedList;

Queue<Integer> queue = new LinkedList<>();

queue.offer(10);
queue.offer(20);
queue.offer(30);

System.out.println(queue.poll());
System.out.println(queue.peek());
System.out.println(queue.size());

## Priority queue (default  min-heap)
import java.util.PriorityQueue;

PriorityQueue<Integer> pq = new PriorityQueue<>();

pq.offer(30);
pq.offer(10);
pq.offer(20);

System.out.println(pq.poll());
System.out.println(pq.peek());
System.out.println(pq.size());




### Throwable
"Throwable is the root superclass of Java's exception-handling mechanism. Both Error and Exception inherit from Throwable.

1. What is an exception?
An exception is an unwanted event that occurs during program execution and disrupts the normal flow of the program.

2. Error is unwanted interupt in program execution and it can't be handle


### 4. Important keywords related to Throwable
Keyword                         	Meaning
try	                        Contains code that may cause an exception
catch	                Handles an exception
finally	                Executes after try/catch in normal completion and most control-flow cases
throw	                 Explicitly throws a throwable object
throws	                Declares possible exceptions in a method signature


1. What is the Java Collections Framework?
The Java Collections Framework is a set of interfaces, classes and algorithms provided by Java to store, manage and manipulate groups of objects efficiently.

Instead of implementing data structures from scratch, we can use ready-made classes such as ArrayList, LinkedList, HashSet and HashMap.

### 1. What is HashMap?
HashMap is a class in Java that implements the Map interface. It stores data in the form of key-value pairs.

Important characteristics:
- Keys must be unique.
- Duplicate keys overwrite their previous values.
- Multiple keys can have the same value.
- It allows one null key and multiple null values.
- It does not guarantee insertion order.
- It is not synchronized by default.

### Internal Working of HashMap in Java
HashMap internally uses an array of buckets, where each bucket stores key-value entries.

When we insert a key-value pair using put():
1. Hashing: HashMap calls hashCode() on the key to calculate its hash.
2. Index calculation: It calculates the bucket index using the hash and array capacity.
3. Storage: The key-value pair is stored in the calculated bucket.
4. Collision handling: If two keys map to the same bucket, Java handles the collision using linked nodes. In Java 8+, heavily populated buckets can be converted into Red-Black Trees.
5. Retrieval: When get() is called, HashMap calculates the bucket index and uses equals() to identify the correct key and return its value.

## Important interview points
- Default initial capacity: 16
- Default load factor: 0.75
- Average time complexity of put() and get(): O(1)
- Collision resolution: Linked nodes / Red-Black Tree.
- hashCode() calculates the hash; equals() checks key equality.


###  HashMap vs Hashtable
Feature         	HashMap	            Hashtable
Synchronization	    Not synchronized	Synchronized
Thread safety	    Not thread-safe	    Thread-safe for individual operations
Performance	        Generally faster	Generally slower
Null key	        Allows one	        Not allowed
Null values	        Allowed	            Not allowed
Introduced	        Java 1.2	        Java 1.0
Legacy status	    Modern collection	Legacy class

### 2. Internal working of HashSet
The most important interview point:

HashSet internally uses a HashMap to store elements.

When you add an element:
1. HashSet calls add(element).
2. Internally, it stores the element as a key in a HashMap.
3. It uses a dummy constant object as the value.
4. HashMap calculates the hash using hashCode().
5. If a collision occurs, equals() checks whether the element already exists.
6. If the element already exists, it is not added again.

