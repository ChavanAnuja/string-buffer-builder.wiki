# StringBuffer and StringBuilder




## What is StringBuffer??

* It is an Mutable classes i.e we can perform various operations such as appending, inserting, deleting, and replacing characters in the sequence.

* It is part of the java.lang package and is designed to be a thread-safe, mutable alternative to the String class. 

* String buffers are safe for use by multiple threads.

* For example, if z refers to a string buffer object whose current contents are "start", then the method call z.append("le") would cause the string buffer to contain "startle", whereas z.insert(4, "le") would alter the string buffer to contain "starlet".

* StringBuffer()-Constructs a string buffer with no characters in it and an initial capacity of 16 characters.

Methods:

1.append()
2.insert()
3.reverse()
4.replace() 
5.delete()
6.capacity()

## What is StringBuilder??

*StringBuilder is a class in Java that provides a mutable sequence of characters, similar to StringBuffer.

*the StringBuilder class is an alternative to the Java Strings Class, as the Strings class provides an immutable succession of characters.

*StringBuilder is essentially the non-synchronized counterpart of StringBuffer.

Methods:

1.append()
2.insert()
3.replace()
4.delete()
5.reverse()
5.capacity()


## Differance in StringBuffer and StringBuilder

*StringBuffer is designed to be thread-safe and StringBuilder is not thread-safe.
*StringBuffer is less efficient in terms of performance and StringBuilder is more efficient.
*Use StringBuffer when we need a mutable sequence of characters, and thread safety is a requirement.
whereas Use StringBuilder when we need a mutable sequence of characters in a single-threaded context.
