The styling conventions that we will be using are largely based off of the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html). When in doubt, consult that guide for clarification on things that are not in this style guide.

**Comments**

Each method should have an accompanying comment explaining its function, inputs, and output. Any side effects of the method should also be noted. In addition, each class should have a comment that describes the use cases of the class. For method and class comments you should use the 
~~~
/**
 * ... comment ...
 */
~~~
commenting syntax. 

We will be using Doxygen to create documentation pages for the project. To install Doxygen follow the instructions linked here: http://www.stack.nl/~dimitri/doxygen/manual/install.html. 
Use the Doxyfile in the RDFS directory for generating the docs by using the command `doxygen Doxyfile`. The generated docs should be located in the html and latex directories.
NOTE: We have now added Doxygen to the continuous integration framework so you don't have to generate the docfiles yourself. When you submit a pull request Doxygen should be run automatically.

