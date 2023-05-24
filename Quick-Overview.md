# Quick Overview

## What is Ribbit?

Ribbit is a compact and extensible system, consisting of a Scheme compiler (RSC) and multiple virtual machines (RVMs), designed to support the Scheme programming language. Scheme, a member of the Lisp family, is known for its minimalistic design and the expressive power of its constructs.

The Ribbit Scheme Compiler (RSC) translates Scheme programs into a platform-independent intermediate representation called ribn (Ribbit Intermediate Bytecode Representation). This intermediate representation can then be interpreted by the Ribbit Virtual Machines (RVMs). The RVMs are lightweight interpreters written in different host languages like JavaScript, Python, and Scheme, allowing the Ribbit Scheme programs to run on a variety of platforms.

One of Ribbit's key features is its small footprint. With an executable footprint of just 4 KB, Ribbit stands as one of the most compact Scheme implementations available. Despite its small size, it doesn't compromise on functionality, offering a full-featured REPL (Read-Eval-Print-Loop) for interactive development.

## Why Use Ribbit?

The design of Ribbit is largely motivated by code mobility, where an executable program can be embedded in a document, email, or website. Ribbit's compactness ensures that program size remains small to minimize transmission or loading time, or to satisfy space constraints. 

Implementing a Scheme system with such a minimal footprint is indeed challenging. Scheme requires support for non-trivial features such as closures, tail calls, first-class continuations, and automatic memory management. Ribbit manages to pack these features within its small footprint, providing a minimalistic yet powerful tool for users.

Whether you're embedding a language in larger software, operating in a resource-constrained microcontroller, or facilitating mobile code transmission, Ribbit is an efficient and minimalistic solution.

---

For more details on the Ribbit architecture, the RSC Compiler, the Ribbit VMs, and other aspects of Ribbit, please refer to the respective sections in our documentation.