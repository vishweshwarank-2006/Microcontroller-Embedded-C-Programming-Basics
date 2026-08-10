PLEASE OPEN THE CODE VERSION FOR A BETTER VIEW OF THIS FILE 

## 📌 Overview

This repository is a curated collection of C programming
implementations, experiments, and problem-solving exercises.

The work progresses from fundamental programming constructs toward
concepts that require a stronger understanding of memory and data
representation, including:

- Arrays and strings
- Functions and modular programming
- Pointers and memory addresses
- Structures and unions
- Bitwise operations
- Bit-fields
- Type casting
- Data alignment
- Macros and constants
- Control-flow programming
- Mathematical operations
- Low-level data representation

The goal is not simply to write C syntax, but to understand how data
is stored, accessed, manipulated, and represented in memory.

---

## 🧭 Repository Roadmap

C Fundamentals
      ↓
Control Flow
      ↓
Functions
      ↓
Arrays & Strings
      ↓
Pointers & Memory
      ↓
Structures & Unions
      ↓
Bitwise Programming
      ↓
Advanced C & Systems Programming

------------------------------------------------------------------------

## 🧰 Technical Focus

  Domain               Topics Practiced
  -------------------- ------------------------------------------------------
  Core C               Variables, data types, operators, expressions
  Control Flow         `if`, `else-if`, `switch`, `for`, `while`
  Functions            Parameters, return values, declarations, definitions
  Arrays               Traversal, passing arrays, manipulation, swapping
  Strings              Character arrays and string fundamentals
  Pointers             Addresses, dereferencing, pointer-based access
  Structures           Initialization, arrays, pointers, records
  Unions               Shared memory and data interpretation
  Bitwise              Masks, shifts, bit setting, bit-level operations
  Bit-fields           Compact data representation
  Memory               Addresses and data alignment
  Type System          Type casting and representation
  Preprocessor         Macros and constants
  Modular Design       Header/source separation and multi-file builds

------------------------------------------------------------------------

# 📂 Project Structure

FOR HOST/
│
├── Arrays/
│   ├── Arrays_main.c
│   ├── Arrays_passing.c
│   └── arrays_swap.c
│
├── ASCII/
│   ├── ASCII_1.c
│   └── ASCII_2.c
│
├── Average/
│   ├── Average_1.c
│   └── Average_2.c
│
├── Bitwise/
│   ├── Bitwise_Even_Odd.c
│   ├── Bitwise_to_Numbers.c
│   └── BitwiseSet.c
│
├── for_loop/
│   ├── for_loop_Even_Number.c
│   └── for_loop_Number_Pyramid.c
│
├── ifelse/
│   ├── ifelse_Biggest_of_Two.c
│   ├── ifelse_cast_vote.c
│   ├── ifelse_statement_cast_vote.c
│   └── ifelseif_Tax.c
│
├── math/
│   ├── math_main.c
│   ├── math.c
│   └── math.h
│
├── Pointer/
│   ├── pointer_1.c
│   ├── pointer_2.c
│   └── pointer_main.c
│
├── structures/
│   ├── struct_array.c
│   ├── struct_init.c
│   ├── struct_Packet_Bitfield.c
│   ├── struct_packet.c
│   ├── struct_Pointer.c
│   └── student_record.c
│
├── union/
│   ├── Unioin_BitExtraction.c
│   └── union_main.c
│
├── while_loop/
│   ├── While_Loop_1_to_10.c
│   └── while_Loop_Even_Num.c
│
├── const_data.c
├── Data_Allignment.c
├── function.c
├── macro.c
├── Strings.c
├── switchCase_Area.c
├── type_cast.c
└── variable_address.c

------------------------------------------------------------------------

# 🧩 Concept Breakdown

## 01 · Arrays

The `Arrays` module focuses on working with contiguous collections of
data.

Includes:

-   Array declaration and initialization
-   Traversal
-   Passing arrays to functions
-   Element manipulation
-   Swapping elements

Arrays/
├── Arrays_main.c
├── Arrays_passing.c
└── arrays_swap.c

---

## 02 · ASCII & Character Representation

ASCII/
├── ASCII_1.c
└── ASCII_2.c

Explores character values and their corresponding numerical ASCII
representations.

------------------------------------------------------------------------

## 03 · Bitwise Programming

Bitwise/
├── Bitwise_Even_Odd.c
├── Bitwise_to_Numbers.c
└── BitwiseSet.c

This area focuses on operations directly at the bit level.

Concepts:

-   AND
-   OR
-   XOR
-   NOT
-   Shift operations
-   Bit masks
-   Bit setting
-   Binary representation

> Bitwise programming is particularly relevant to embedded systems,
> firmware, device drivers, networking, and systems-level development.

------------------------------------------------------------------------

## 04 · Control Flow

### `for` Loops

for_loop/
├── for_loop_Even_Number.c
└── for_loop_Number_Pyramid.c

### `while` Loops

while_loop/
├── While_Loop_1_to_10.c
└── while_Loop_Even_Num.c

These implementations demonstrate iterative problem solving, conditions,
counters, and pattern generation.

------------------------------------------------------------------------

## 05 · Conditional Logic

ifelse/
├── ifelse_Biggest_of_Two.c
├── ifelse_cast_vote.c
├── ifelse_statement_cast_vote.c
└── ifelseif_Tax.c

Topics:

-   `if`
-   `else`
-   `else-if`
-   Comparisons
-   Decision making
-   Nested conditions
-   Practical conditional logic

------------------------------------------------------------------------

# ⚙️ Functions & Modular Programming

The `math` directory demonstrates a more structured approach to C
development:

math/
├── math_main.c
├── math.c
└── math.h


------------------------------------------------------------------------

# 🧠 Pointers & Memory

Pointer/
├── pointer_1.c
├── pointer_2.c
└── pointer_main.c

Pointers are central to C and provide direct access to memory.

Practiced concepts:

-   Address-of operator `&`
-   Dereference operator `*`
-   Pointer variables
-   Memory addresses
-   Pointer-based data access
-   Passing data through addresses

Additional memory-oriented examples:

variable_address.c
Data_Allignment.c

------------------------------------------------------------------------

# 🏗️ Structures

structures/
├── struct_array.c
├── struct_init.c
├── struct_Packet_Bitfield.c
├── struct_packet.c
├── struct_Pointer.c
└── student_record.c

The structure examples explore user-defined data types and organized
memory layouts.

Includes:

-   Structure initialization
-   Arrays of structures
-   Structure pointers
-   Packet-oriented structures
-   Bit-fields
-   Record modeling

------------------------------------------------------------------------

# 🔬 Unions & Bit Extraction

union/
├── Unioin_BitExtraction.c
└── union_main.c

Explores how union members share the same memory region.

Key concepts:

-   Shared memory
-   Data interpretation
-   Memory representation
-   Bit extraction
-   Low-level programming techniques

------------------------------------------------------------------------

# 🧮 Mathematical Operations

Average/
├── Average_1.c
└── Average_2.c

------------------------------------------------------------------------

# 🔤 Strings & Character Data

Strings.c

Introduces character arrays and fundamental string-handling concepts in
C.

------------------------------------------------------------------------

# 🧱 Type Casting

type_cast.c

Demonstrates conversion between different data types and provides
practical exposure to C's type system and data representation.

------------------------------------------------------------------------

# 🧾 Macros & Constants

macro.c
const_data.c

C preprocessor and constant-data concepts are explored through focused
examples involving macros and constants.

------------------------------------------------------------------------

# 🔀 Switch-Case

switchCase_Area.c

Demonstrates multi-branch decision making using the `switch` statement.

------------------------------------------------------------------------

# 🎯 Engineering Objectives

The repository is developed around the following objectives:

### 01 --- Build Strong C Fundamentals

Develop fluency with the language's syntax, operators, control
structures, and functions.

### 02 --- Understand Memory

Move beyond surface-level programming and understand addresses,
pointers, alignment, structures, and unions.

### 03 --- Develop Low-Level Thinking

Use bitwise operations and data representation exercises to reason about
information at the binary level.

### 04 --- Practice Modular Development

Understand how headers, source files, declarations, and definitions work
together.

### 05 --- Strengthen Problem-Solving

Solve small, focused programming problems and progressively increase
conceptual complexity.

------------------------------------------------------------------------

# 🔌 Embedded C & Firmware Development

In addition to the core C programming exercises, this repository also
contains a dedicated set of Embedded C and hardware-oriented
implementations.

These projects extend the learning path from standard C programming into
practical firmware concepts involving GPIO, LEDs, digital inputs,
interrupts, memory access, bit-fields, structure packing, and keypad
interfacing.

The Embedded C exercises are organized as follows:

Embedded C/
│
├── 001HelloWorld/
├── 002Sizeof/
├── 003Add/
├── 004led_on/
├── 005led_toggle/
├── 006pin_read/
├── 007volatile/
├── 008button_ISR/
├── 009packed_Vsnopacked/
├── 010led_toggle_bitfields/
└── 011keypad/

The numbered structure represents a progressive learning path, beginning
with basic C concepts and gradually moving toward hardware interaction
and low-level Embedded C programming.

------------------------------------------------------------------------

# ⚡ Embedded C Concept Progression

C Basics
   ↓
Data Types & sizeof
   ↓
Basic Operations
   ↓
LED Control
   ↓
LED Toggling
   ↓
Digital Pin Reading
   ↓
volatile
   ↓
Button Interrupts / ISR
   ↓
Packed vs Non-Packed Structures
   ↓
Bit-fields
   ↓
Keypad Interfacing

------------------------------------------------------------------------

## 001 · Hello World

The `001HelloWorld` project establishes the basic Embedded C development
environment and introduces the fundamental program structure used in
subsequent exercises.

------------------------------------------------------------------------

## 002 · sizeof

The `002Sizeof` project focuses on the `sizeof` operator and develops an
understanding of data type sizes and memory requirements.

Key concepts:

-   `sizeof`
-   Data types
-   Memory requirements
-   Data representation

------------------------------------------------------------------------

## 003 · Add

The `003Add` project provides a basic implementation of arithmetic
operations and reinforces fundamental C expressions and operations.

------------------------------------------------------------------------

## 004 · LED ON

The `004led_on` project introduces hardware-oriented programming through
LED control.

Key concepts:

-   Digital output
-   GPIO fundamentals
-   Hardware control
-   Firmware execution

------------------------------------------------------------------------

## 005 · LED Toggle

The `005led_toggle` project extends GPIO programming by controlling the
LED state repeatedly.

Key concepts:

-   GPIO output
-   LED state control
-   Repeated execution
-   Hardware interaction

------------------------------------------------------------------------

## 006 · Pin Read

The `006pin_read` project introduces digital input by reading the state
of a hardware pin.

Key concepts:

-   GPIO input
-   Digital signals
-   Pin state detection
-   Hardware-to-software interaction

------------------------------------------------------------------------

## 007 · volatile

The `007volatile` project explores the `volatile` qualifier, an
important concept in Embedded C where values may change independently of
the normal program execution flow.

Key concepts:

-   `volatile`
-   Memory access
-   Hardware registers
-   Compiler optimization
-   Hardware-controlled values

------------------------------------------------------------------------

## 008 · Button ISR

The `008button_ISR` project introduces Interrupt Service Routines
(ISRs) through button-driven interrupt handling.

Key concepts:

-   Interrupts
-   ISR
-   Event-driven execution
-   Button input
-   Hardware events

This provides a transition from continuous polling toward
interrupt-driven firmware design.

------------------------------------------------------------------------

## 009 · Packed vs Non-Packed Structures

The `009packed_Vsnopacked` project focuses on how structures are arranged
in memory and how packing can affect their memory layout.

Key concepts:

-   Structure layout
-   Padding
-   Alignment
-   Packed structures
-   Memory efficiency
-   Data representation

These concepts are especially relevant when working with binary data,
communication protocols, hardware interfaces, and memory-constrained
systems.

------------------------------------------------------------------------

## 010 · LED Toggle with Bit-fields

The `010led_toggle_bitfields` project combines LED control with
bit-field-based data representation.

Key concepts:

-   Bit-fields
-   Bit-level representation
-   GPIO-related control
-   Compact data organization
-   Low-level C programming

------------------------------------------------------------------------

## 011 · Keypad

The `011keypad` project introduces keypad interfacing and extends the
repository toward practical embedded input handling.

Key concepts:

-   Keypad interfacing
-   Digital input
-   GPIO
-   Input scanning
-   Hardware interaction
-   Embedded application logic

------------------------------------------------------------------------
