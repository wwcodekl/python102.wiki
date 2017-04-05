# The Python Language
Python is an example of a high-level language; other high-level languages you might have heard of are C++, PHP, and Java. There are also low-level languages, sometimes referred to as machine languages or assembly languages. Machine language is the encoding of instructions in binary so that they can be directly executed by the computer. **Computers can actually only execute programs written in machine language**. Thus, programs written in a high-level language (and even those in assembly language) have to be processed before they can run.

![High level vs low level language](https://github.com/wwcodekl/python102/blob/master/images/python1.png)

# Interpreter vs. Compiler
Two kinds of programs process high-level languages into low-level languages: interpreters and compilers. An interpreter reads a high-level program and executes it, meaning that it does what the program says. It processes the program a little at a time, alternately reading lines and performing computations.

![Interpreter Illustration](http://interactivepython.org/runestone/static/thinkcspy/_images/interpret.png)

A compiler reads the program and translates it completely before the program starts running. In this case, the high-level program is called the source code, and the translated program is called the object code or the executable. Once a program is compiled, you can execute it repeatedly without further translation.

![Compiler Illustration](http://interactivepython.org/runestone/static/thinkcspy/_images/compile.png)

Many modern languages use both processes. They are first compiled into a lower level language, called byte code, and then interpreted by a program called a virtual machine. Python uses both processes, but because of the way programmers interact with it, it is usually considered an interpreted language.