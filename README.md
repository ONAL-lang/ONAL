# ONAL

### Open Numerical Algorithm Language

A vendor-neutral language and specification for numerical algorithms.

---

## What is ONAL?

ONAL defines a **standardized language for array-based numerical computing**.

It separates:

* **algorithm semantics**
  from
* **execution and performance**

Algorithms written in ONAL remain valid across:

* runtimes
* hardware
* compilers
* vendors

---

## Core Idea

```text
Algorithm (ONAL)
        ↓
Compiler / Accelerator
        ↓
Optimized execution
```

ONAL defines **what a program means**, not how it runs.

---

## Why ONAL?

Modern numerical stacks mix:

* language semantics
* execution strategy
* hardware concerns

This leads to:

* vendor lock-in
* non-portable algorithms
* complex compiler pipelines

ONAL solves this by providing a **stable semantic layer**.

---

## Key Features

* Array-based numerical language
* No implicit aliasing
* Explicit shared mutation
* Compiler-friendly semantics
* Vendor-neutral specification
* Bridge model for existing libraries
* Multiple semantic profiles (e.g. NumPy, MATLAB)

---

## Semantic Profiles

ONAL supports different array semantics through **profiles**:

* NumPy-style semantics
* MATLAB-style semantics
* Custom profiles (within defined rules)

---

## Bridge Model

Existing numerical libraries can be integrated via **bridges**:

* map external types to ONAL
* define semantic compatibility
* allow compilers to operate without rewriting code

---

## Project Status

Design phase

Current focus:

* core language semantics
* array model
* mutation rules
* semantic profiles
* bridge architecture

---

## Repository Structure

* `/rfcs` – language specification (source of truth)
* `/docs` – documentation
* `/src` – reference implementation

---

## Contributing

* Discuss ideas via Issues
* Propose changes via RFCs
* Participate in design decisions

---

## Vision

ONAL aims to become a **portable foundation for numerical computing**, enabling:

* reusable algorithms
* independent compiler innovation
* long-term stability of numerical software

---

## License

Apache-2.0 License
