### 레퍼런스 
[Java - Library vs Framework](https://www.programcreek.com/wp-content/uploads/2011/09/framework-vs-library.png)
     
# 1. Key Difference and Definition of Library and Framework
     The key difference between a library and a framework is "Inversion of Control".
     when you `call a method from a library`, `you are in control`. But `with a framework`, **the control is inverted: the framework calls you.**

![framework-vs-library](https://www.programcreek.com/wp-content/uploads/2011/09/framework-vs-library.png)

# Library
- A library is just a collection of class definitions
- The reason behind is simply code **reuse, i.e. get the code** that **has already been written by other developers.**
- The `classes` and `methods` normally define specific operations in a domain specific area. 
  - For example, there are some libraries of mathematics which can let developer just call the function without redo the implementation of how an algorithm works.


# Framework
- 모든 제어의 흐름이 프레임워크 내에 존재한다.
- 미리 정의된 white spots
- In `framework`, `all the control flow is already there`, and there's a bunch of predefined white spots that you should fill out with your code. A framework is normally more complex. It defines a skeleton where the application defines its own features to fill out the skeleton. In this way, your code will be called by the framework when appropriately. The benefit is that developers do not need to worry about if a design is good or not, but just about implementing domain specific functions.

