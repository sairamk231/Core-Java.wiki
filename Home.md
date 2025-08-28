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
3. JDK contains development tools and JRE
     Development Tools:
      - javac : Java Compiler - source code(.java) - byte code(.class)
      - jdb : Java Debugging tool
      - jar : Java Archiver
      - java : java interpreter - .class class files into machine code - ready for JVM
4. JRE for executing the java program
5. JVM: It is a interpreter that it will convert the byte code to machine code and it will execute the program.![alt](url)
    a. Class Loader: Loading, linking, initializing
    b. Byte code verifier: Check the bytecode for any illigal code.
    c. Byte code interpreter: slower
    d. JIT Compiler: (faster and boosts the performance of the application during runtime)

**static: If you want to use anything from the class without creating an object then static should be declared.

