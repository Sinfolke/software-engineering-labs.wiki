# Formula Calculator SRS

## 1. Purpose
<img width="297" height="122" alt="image" src="https://github.com/user-attachments/assets/7d1f54c5-1ba5-4814-8d35-0c36e400789f" />

The program is a user-friendly calculator of the above formula. It catch as possible more user errors and shows them with friendly interface. The interface is built on base of wireframes and arrange it under menus
### 1.1 Definitions
| Term | Meaning |
| --- | --- |
| `x_start`, `x_end` | First value of x and the range limit, which is included if reached |
| `step` | Amount added to x to get the next value |
| `n` | Integer that sets how many terms or factors the formula uses |
| `x`, `y` | Current input value and its result |
### 1.2 System Overview
It is console based calculator with interface applied through **std::cin** and **std::cout**; User does navigation through choosing number from 0. 0 is reserved for getting back: whether to switch one topper menu or do not read/write file. 


<img width="649" height="307" alt="image" src="https://github.com/user-attachments/assets/0e5725c2-6bc8-47e7-9228-25cc3622780a" />

Above is an example menu of the program

### 1.3 References
- Karina Melnyk, *Methodical Recommendation to Software Engineering Laboratory Practice*, NTU “KhPI”, 2026, Table 1.1 and Laboratory 4, pp. 51–54.
- Laboratory 2, *Coding of Domain*, and Laboratory 3, *Planning of System Activities*. [Previous reports](https://github.com/Sinfolke/software-engineering-labs/tree/main/Report)
- [Calculator source](https://github.com/Sinfolke/software-engineering-labs/tree/main/src) and [Lab 4 tracking issue](https://github.com/Sinfolke/software-engineering-labs/issues/8).

## 2. Overall description

### Product perspective

This is local-running, end-to-end complete implementation of formula calculator. It can be quickly and reliably used by plenty of users without losing understanding of it's high-level work.  

### System interfaces

The program is built on standard CMake and C++ 14 versions. It can be reliably compiled on Unix or Windows based systems and run with no additional setup efforts. No shared libraries nor dependencies required - the program is completely standalone app. 

### User interfaces

The program checks the parameters before calculating. It reports invalid input and tells you if it cannot open a file. You can correct the input and try again.

### Hardware Interfaces

User must have a working keyboard and an OS environment.

### Software interfaces

The software does not interact with any external library explicitly. It interacts with C/C++ runtime (libstdc++/libc++) as the standard requirement of major source code compilers. 

### Communication Interfaces

This app does not have outbound communication with network or other apps. 

### Memory Constraints

This app is expected to run smoothly and without visible issues under general-purpose system and hardware conditions. OS must not be under critical load when running. 

### Design Constraints

The app does not have any limitations. Changing programming language, changing architecture or porting to another platform is free to any developer.

### Product functions

- input values from console or with file
- Calculate formula's result
- view step-by-step calculation
- write output to file
- catch errors and fix input

### User characteristics

The user must 

## 3. Specific requirements

### 3.1 External interfaces

| Interface | Format or operation |
| --- | --- |
| Input menu | Choose 1 to read a file or 2 to enter values at the keyboard. |
| Main menu | Choose 1 to calculate, 2 to save the results, or 3 to enter new values. |
| Exit and cancellation | Choose 0 in a menu to exit. Enter `0` at a file-path prompt to cancel the file operation. |
| Input file | Exactly four base-10 integers separated by whitespace, in the order `x_start x_end step n`. |
| Console result | One line for each value of x, in the form `x: <value>; y: <value>`. |
| Output file | One line for each value of x, in the form `<x> <y>`. You choose where to save the file. |

### 3.2 Functional requirements

- **FR-01. Read keyboard input.** The calculator must ask for `step`, `n`, `x_start` and `x_end`. It must require a positive step and let the user correct an invalid range.
- **FR-02. Read file input.** The calculator must accept four integers in the format above. It must reject input with missing values, extra values, entries that are not integers, or values outside the supported integer range. A file can specify a positive or negative step.
- **FR-03. Check the parameters.** The calculator must require `n ≥ 2` and a nonzero step. A positive step requires `x_start ≤ x_end`. A negative step requires `x_start ≥ x_end`. If the endpoints are equal, the calculator must give one result.
- **FR-04. Step through the range.** The calculator must start at `x_start` and add `step` to get each next value. It must include `x_end` if a step lands on it and stop before going past it.
- **FR-05. Apply the Variant 4 formula.** The calculator must use the branch below that matches each value of x. Zero uses the nonnegative branch.
- **FR-06. Show results.** The calculator must print each x and its result in the order it calculates them.
- **FR-07. Save results.** After a calculation, the calculator must write the results to the chosen text file in the same order it printed them. It must report any file open or write error it detects.
- **FR-08. Repeat or exit.** The calculator must let the user enter new parameters after a run or exit from a menu.

**Variant 4 expression**

| Condition | Expression |
| --- | --- |
| x < 0 | y = ∑ (x + i)² + 5x, summing over i = 1, …, n |
| x ≥ 0 | y = ∏ᵢ ∏ⱼ [i + x²/(i + j) − 3j], with i = 0, …, n and j = 1, …, n − 1 |
### 3.3 Performance and capacity

If the calculator processes `m` values of x, it stores `m` results. Each negative x takes `n` terms to calculate. Each x that is zero or positive takes `(n + 1)(n − 1)` factors. The lab sets no target for speed or memory use.

### 3.4 Logical data storage

The input and output are separate plain-text files. The calculator keeps the current parameters and results in memory. Save the results to a file to keep them after closing the program.

### 3.5 Software system attributes

| Attribute | Requirement or constraint |
| --- | --- |
| Reliability | Check the parameters before calculating. Show input errors and report problems opening or writing files. |
| Availability | Run locally as long as the executable, a terminal and any files needed for the operation are available. |
| Security | Use the file permissions of the person running the program. Saving to an existing writable file replaces its contents. |
| Maintainability | Keep the calculation code in a separate source module from the menus and file handling. |
| Portability | Build with a C++20 compiler and CMake. Console clearing depends on the operating system. |

### 3.6 Operating environment

The calculator needs a computer that can run the compiled C++ program, with a terminal and keyboard. Reading or saving files also requires access to local storage.
