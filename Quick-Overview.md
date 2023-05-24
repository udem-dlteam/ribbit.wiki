# Quick Overview

## What is Ribbit?

Ribbit is a compact, extensible, and lightweight virtual machine specifically designed for the Scheme programming language. Scheme, a member of the Lisp family, is renowned for its minimalistic design and expressive power. With its 4 KB executable footprint, Ribbit is one of the most compact Scheme systems available. What sets it apart is its support for a Read-Eval-Print-Loop (REPL), an interactive development environment. Ribbit achieves the delicate balance of providing users with a powerful, extensible, and interactive Scheme system in a compact package.

## Why Use Ribbit?

Ribbit was born out of the motivation for code mobility. It is designed for scenarios where an executable program needs to be embedded in a document, email, or website, ensuring its size remains small enough to minimize transmission or loading time, or to satisfy space constraints. 

While the space used during the program's execution is secondary, Ribbit ensures compactness at all stages. Ribbit is even smaller than PICOBIT, which currently ranges between 5-15 KB on PIC microcontrollers and lacks a REPL due to its design.

Aiming for a blend of minimalism and functionality, Ribbit sets a target of fitting a REPL and as extensive a library as possible within its tiny footprint. This is a challenging goal as a Scheme system must support non-trivial features like closures, tail calls, first-class continuations, and automatic memory management. 

Whether you're looking to embed a language in a larger software, operate in a resource-constrained microcontroller, or facilitate mobile code transmission, Ribbit is your efficient and minimalistic solution.

---

Remember, this section serves as an introduction to Ribbit. For more detailed information on installation, extending Ribbit, its architecture, and more, please refer to the respective sections in our documentation.