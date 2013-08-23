To maintain the consistency and quality of the code base all libpropeller classes must adhere to the following:

1. All classes must be have the code defined in the header (inline). The only exceptions are .S assembly files and .cpp files with static variable allocation.
2. All classes must have Javadoc Doxygen compatible documentation (as shown [here](https://rawgithub.com/libpropeller/libpropeller.docs/master/html/index.html)).
3. All classes must follow the C++ style guidelines.
4. All classes must have some sort of unit tests that pass(even if it does nothing more than pass a single test).

If you're interested in contributing the project contact SRLM.