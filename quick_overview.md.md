## First of all, what is Ribbit ?

Ribbit is two things : 
 - The Ribbit Scheme Compiler (RSC) : An AOT compiler from scheme to a bytecode representation, that we call ribn (like a ribbon)
 - The Ribbit Virtual Machine (RVM) : Miltiple virtual machine in multiple languages that can read the ribn and interpret it

The goal of Ribbit is to **minimize it's code footprint**. This mean that the design chooses are all made to minise the size of the generated code. This is an interesting problem as we try to minimize the size of the ribn, as well as the size of the code that interpret's it (RVMs).

## The bytecode 

The bytecode is quite small, consisting of only 6 instructions. 

TODO