## **1.What is StringBuffer?**

* StringBuffer is a class in Java that represents a mutable sequence of characters. 
* provides an alternative to the immutable String class, allowing you to modify the contents of a string without creating a new object every time.

**Here are some important features and methods of the StringBuffer class:**

* StringBuffer objects are mutable, meaning that you can change the contents of the buffer without creating a new object.

* The initial capacity of a StringBuffer can be specified when it is created, or it can be set later with the ensureCapacity() method.

* The append() method is used to add characters, strings, or other objects to the end of the buffer.

* The insert() method is used to insert characters, strings, or other objects at a specified position in the buffer.

* The delete() method is used to remove characters from the buffer.

* The reverse() method is used to reverse the order of the characters in the buffer.


**Example of using StringBuffer to concatenate strings:**

public class StringBufferExample 

{

public static void main(String[] args)

    {

        StringBuffer sb = new StringBuffer();
        sb.append("Hello");
        sb.append(" ");
        sb.append("world");
        String message = sb.toString();
        System.out.println(message);

    }
}

## **2.When to use StringBuffer**

* If the Object value can change and will only be accessed from a single thread, use a StringBuilder because StringBuilder is unsynchronized.

* In case the Object value can change, and will be modified by multiple threads, use a StringBuffer because StringBuffer is synchronized.

* Use StringBuffer when you need to efficiently modify strings, especially within loops or in a multithreaded environment, due to its mutable and thread-safe nature.

## **3.What are available methods for StringBuffer**

StringBuffer offers several methods to manipulate strings:

1)append()

2)insert()

3)delete()

4)reverse()

5)replace()


## **4.What is StringBuilder?**

* StringBuilder in Java represents a mutable sequence of characters.

* Since the String Class in Java creates an immutable sequence of characters, the StringBuilder class provides an alternative to String Class, as it * * creates a mutable sequence of characters.

* The function of StringBuilder is very much similar to the StringBuffer class, as both of them provide an alternative to String Class by making a mutable sequence of characters.

* However, the StringBuilder class differs from the StringBuffer class on the basis of synchronization. 

* The StringBuilder class provides no guarantee of synchronization whereas the StringBuffer class does.

* Therefore this class is designed for use as a drop-in replacement for StringBuffer in places where the StringBuffer was being used by a single thread (as is generally the case).


**Example of using StringBuilder :**

public class StringBuilderExample
 {

    public static void main(String[] args) 
{

        StringBuilder sb = new StringBuilder();

        sb.append("Hello");

        sb.append(" ");

        sb.append("world!");

        System.out.println(sb.toString()); // Output: "Hello world!"
         
        sb.insert(6, "beautiful ");

        System.out.println(sb.toString()); // Output: "Hello beautiful world!"
         
        sb.reverse();

        System.out.println(sb.toString()); // Output: "!dlrow lufituaeb olleH"

    }
}

## **5.When to use StringBuilder**

* Strings should always be used unless string builders offer an advantage in terms of simpler code (see the sample program at the end of this section) or better performance.

* For example, if you need to concatenate a large number of strings, appending to a StringBuilder object is more efficient.

* Use StringBuilder when you need to efficiently manipulate strings in a single-threaded environment, especially for tasks like string concatenation or building strings dynamically, without the overhead of synchronization.

## **6.What are available methods for StringBuilder**


StringBuilder offers several methods to manipulate strings:

1)append() 

2)insert() 

3)replace()

4)reverse()
 
5)delete()

6)capacity()