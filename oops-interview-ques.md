  **What is class?**
> A class is a blueprint or a template from which objects are created. It is a logical entity that defines the state(data) and behaviour(methods) of the object. A class is a group of objects that have common properties.

**what is object?**
An object is a real-world entity and an instance of a class. It represents the state and behavior of an object defined by its class.

**Constructor**
A constructor is a special type of method that is used to initialize an object. It has the same name as the class and does not have a return type(not even void). It is automatically called when an object is created using the 'new' keyword.

**Types of constructors:**
1. Default constructor: Provided by the Java compiler if no constructor is explicitly defined in the class. It initializes instance variables with default values (eg: 0 for int, null for objects like string,Integer).

2. No-argument constructor: A constructor without any parameters, explicitly defined by the programmer.

3. Arguments constructor: A constructor with parameters, used to initialize the instance variables of an object with the provided values.

**Can a constructor be overloaded?**
yes, It can be overloaded based on the number and type of parameters, similar to methods.

Strings: In Java, string is a class that represents sequences of characters. String objects are immutable means once created, their values cannot be changed.

 What is the difference between String, StringBuilder, and StringBuffer in Java?

**Answer:**  
- `String` is immutable, meaning once created, its value cannot be changed.
- `StringBuilder` and `StringBuffer` are mutable, allowing modification of their contents.
- `StringBuffer` is thread-safe (synchronized), whereas `StringBuilder` is not thread-safe and is faster in single-threaded scenarios.


