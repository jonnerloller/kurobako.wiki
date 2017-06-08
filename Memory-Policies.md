# Memory Manager
Has to be the first thing initialized before running the rest of the engine. 

## Stack Memory
This is memory that will be used for objects whose initialization is determined at compile-time. For example the memory manager, all the singletons, the systems, and the string area. Destruction has to happen in the reverse order as initialization, so directly using the stack memory may not be the best choice, unless you are clear on what you are doing. Generally speaking, Stack memory is memory that the Memory manager uses internally to do stuff. Steer clear if possible.

## Heap Memory
Memory that is very similar to concepts oh so familiar i.e (new, free). The heap memory will be allocated in 1 huge chunk at the starts, and dished out whenever requested. The size of the object has to be known at runtime. This also means that we are denying all rights to allocating dynamic sized arrays/arrays whose size are unknown at runtime.

### But how am I going to allocate dynamically sized arrays now?
All memory has to be pre-reserved. Think of every dynamically sized array as a Fixed size vector. I know it's oxymoronic, but that's the way it is.

### General Tips for using Heap Memory
I suggest the following.
* Stick to structs with compile-time known sized arrays
* Dynamic Arrays of known sizes. i.e HeapNewArray<Type,Size>
* Perhaps our own structure that makes a vector from an array.