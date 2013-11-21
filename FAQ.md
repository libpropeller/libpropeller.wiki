## Why C++ and not C?
C++ allows for code to be better organized than in C with little to no impact on performance or binary size. Converting a set of global functions (C) to class static functions (C++) takes on the order of 4-8 bytes and has no performance impact.

libpropeller uses a subset of the C++ language that is appropriate for the Propeller. In particular, we do not use exceptions, RTTI, polymorphism, or the C++ standard library. Instead we use plain old classes with minimal inheritance and the C standard library (where needed).

## Why is all the code inline in headers?
There's a whole page for that [here](https://github.com/libpropeller/libpropeller/wiki/Inline-Code-in-Headers-Justification).

## Some files seem super small! What's up?
libpropeller makes extensive use of symbolic links instead of hard files. This prevents problems with multiple copies of a file in the repository, but it does add some complexity. If your hard drive format doesn't support symlinks then you'll have to manually copy the files. Files that are typically symlink'd are makefiles and run scripts.

## Where can I find the webpage API documentation?
https://rawgithub.com/libpropeller/libpropeller.docs/master/html/index.html

## Why is the documentation in a separate repository?
The documentation takes up a bunch of space and has lot's of binary files. By putting it in a different repository we reserve the option to delete the docs and start from scratch. We don't care too much about the history, but we do like to keep everything in one place (Github).

## How does libpropeller compare to the standard library?
In practice, it's difficult to compare. Every library has different needs. So, I'll give a trivial example: Hello World. Here's a program using the standard library:

    #include <stdio.h>
    int main(){
        printf("Hello World");
        return 0;
    }

Downloaded size is 11548 bytes. Here's the equivalent libpropeller solution: 

    #include "libpropeller/serial/serial.h"
    int main(){
        Serial debug;
        debug.Start(31,30,115200);
        debug.Put("Hello World");
        return 0;
    }

A little bit more verbose in the source, but it's only 2876 bytes downloaded. That's more than 4x smaller!

Both were compiled with `-mcmm -Os -fno-exceptions -ffunction-sections -fdata-sections -fno-rtti -Wl,--gc-sections`, among other options.