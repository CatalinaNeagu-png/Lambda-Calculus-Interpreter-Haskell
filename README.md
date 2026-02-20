# Lambda Calculus Interpreter (Haskell)

This project is a complete **Lambda Calculus Interpreter** built in Haskell. It allows users to define lambda expressions, bind them to macros, and evaluate them using different reduction strategies (Normal Order and Applicative Order).

## Features

### 1. Core Lambda Calculus Support
The interpreter handles the three fundamental building blocks of Lambda Calculus:
* **Variables**: Simple identifiers like `x`, `y`, `z`.
* **Abstractions**: Functional definitions using the syntax `λx.e`.
* **Applications**: Applying functions to arguments `(e1 e2)`.
* **Macros**: Named expressions that can be reused within the environment.

### 2. Reduction Strategies
The engine supports two primary ways to evaluate expressions:
* **Normal Order (Lazy)**: Reduces the leftmost-outermost redex first. Guaranteed to find a normal form if one exists.
* **Applicative Order (Eager)**: Reduces arguments before applying the function.

### 3. Built-in Standard Library (Church Encodings)
The project includes a `Default Context` containing standard combinators and encodings:
* **Combinators**: Identity (I), Constant (K), Mockingbird (M), and the Y Combinator for recursion.
* **Church Booleans**: `TRUE`, `FALSE`, and logical operators (`AND`, `OR`, `NOT`, `XOR`).
* **Church Numerals**: Support for natural numbers (`N0`, `N1`, `N2`), successors, and arithmetic (`ADD`, `SUB`, `MULT`).
* **Church Pairs**: Implementation of `PAIR`, `FST` (first), and `SND` (second).

## Technical Implementation

### Domain Modeling
The interpreter uses **Algebraic Data Types (ADTs)** to represent the syntax tree:
```haskell
data Lambda = Var String
            | App Lambda Lambda
            | Abs String Lambda
            | Macro String