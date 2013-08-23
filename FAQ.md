## Why C++ and not C?
C++ allows for code to be better organized than in C with little to no impact on performance or binary size. Converting a set of global functions (C) to class static functions (C++) takes on the order of 4-8 bytes and has no performance impact.

libpropeller uses a subset of the C++ language that is appropriate for the Propeller. In particular, we do not use exceptions, RTTI, polymorphism, or the C++ standard library. Instead we use plain old classes with minimal inheritance and the C standard library (where needed).

## Why is all the code inline in headers?
There's a whole page for that [here](https://github.com/libpropeller/libpropeller/wiki/Inline-Code-in-Headers-Justification).

## Some files seem super small! What's up?
libpropeller makes extensive use of symbolic links instead of hard files. This prevents problems with multiple copies of a file in the repository, but it does add some complexity. If your hard drive format doesn't support symlinks then you'll have to manually copy the files. Files that are typically symlink'd are makefiles and run scripts.

## Where can I find the webpage API documentation?
...