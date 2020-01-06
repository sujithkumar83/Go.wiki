# The Go Wiki

## Introduction to Go

Go or Golang is a programming language developed at Google. Ken Thompson (known for his work on Unix operating system) is one of the co-creators. Others involved are Rob Pike, and Robert Griesemer  

## The motivation behind its creation
The four important things a language must thrive to achieve is speed/efficiency, reliability, scale, and simplicity. Scala seems to have lost it's way on simplicity also it depends on Java for compilation. Java is a bit verbose and slightly less efficient but arguably is very reliable and easily scalable. C or C++ is obviously great at speed, scale, and reliability but they are not simple enough. Python is a widely adopted language and very simple to write but not so efficient and reliable.

Go seems to be written for system engineers (at the time of writing this). It is not a OO language at all. You almost need to unlearn OOP to learn it properly. You can get around it using Structs and interfaces though. (Interfaces :( )

Some of the major highlights of Go is ease and simplicity. Setting a web server took 16 lines of code (link to follow)! Its concurrency model and its package based code management seemed to most appealing to me. 

## Characteristics of Go
* Statically typed compiled language.
* Strings in Go are UTF-8 encoded by default.
* Built-in concurrency model (GoRoutines).
* It has a built-in garbage collector and memory safety.

## How does it compare with other languages?

There is a very interesting Google Paper which sheds light on some Benchmarks (Scala, Go, Java, C++). [Here](https://days2011.scala-lang.org/sites/days2011/files/ws3-1-Hundt.pdf)

There finding were that C++ was performance wise th best although needing very complicated tuning efforts. Scala's concise notation and powerful language features allowed for the best optimization of code complexity. The Java version was probably the simplest to implement, but the hardest to analyze for performance. Specifically the effects around garbage collection were complicated and very hard to tune. Since Scala runs on the JVM, it has the same issues.

Go offers interesting language features, which also allow for a concise and standardized notation. The compilers for this
language are still immature, which reflects in both performance and binary sizes. Overall it performed favorably against most metrics. 
This is a bit dated (2011) and Go has matured much since then.  







