Welcome to the Core-Java wiki!

**# ## Java Editions:**
There are 3 Java Editions:
1. Java SE(Standard Edition)
   - Standalone applications at client side
2. Java EE(Enterprise Edition)
   -enterprise applications
   - Large scale applications, web-based applications
3. Java ME(Micro Edition)
   - embedded system application
   - develop applications on mobiles, embedded systems

## # **## Java Architecture:** 
1. For Developing Java program we need JDK(Java Development Kit)
2. For Executing the program we need JRE(Java Runtime Environment). JRE contains library of Java classes.
3. JDK contains development tools + JRE
     Development Tools:
      - javac : Java Compiler - source code(.java) - byte code(.class)
      - jdb : Java Debugging tool
      - jar : Java Archiver
      - java : java interpreter - .class class files into machine code - ready for JVM
4. JRE for executing the java program. JRE contains JVM+Libraries
5. JVM: It is a interpreter that it will convert the byte code to machine code and it will execute the program.
    a. Class Loader: Loading, linking, initializing
    b. Byte code verifier: Check the bytecode for any illigal code.
    c. Byte code interpreter: slower
    d. JIT Compiler: (faster and boosts the performance of the application during runtime)

JDK: 

**JVM**: It is like the engine that runs java byte code.

Responsibilites:

Loads byte code into memory.

verifies code for security.

Interprets/compiles byte code to machine code using JIT (Just-In-Time Compiler)

Executes on the host OS (Windows, Linux, Mac, etc.)


## public static void main(String[] args)
****static**: If you want to use anything from the class without creating an object then static should be declared.

*There should be exactly one public class in a file and the name of the file should be the same as that of the class.

**The main() is always defined as static (anything defined as static belongs to that class and can be accessed directly by the JVM).

**since the main() does not return anything to the JVM, void is used as return type.

## Varibles:
### 1. Local Variable:
         declared inside a method and can be used only inside that method. must be initialized before use.

### 2. Instance variable (non-static):
         - declared inside a class, outside of all the methods without using static keyword.
         - each object has its own set of instance variables accessed using object reference.
         - if it is not initialized by a programmer, then compiler will initialize it to default value.

### Static variable:
         - declared inside a class, outside of all the methods, using static keyword.
         - accessed using name of the class. If it is not initialized by a programmer, then compiler will initialize to default.

