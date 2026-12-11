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

User should understand how to use terminal and terminal-based applications. They must be able to follow briefly described instructions in **English**. An optional requirement is work with files. Understanding how to use OS is assumed.

### Constraints, assumptions and dependencies

| Short Meaning | Category | Description |
| --- | --- | --- |
| Formula Compliance | Constraints | The application must strictly follow the formula specified in the assignment. |
| Programming Language | Constraints | The application must be implemented in C++. |
| User Experience | Assumptions | Users are assumed to have basic knowledge of mathematics and computers. |
| Operating System | Dependencies | The application requires a stable and supported operating system. |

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

| ID | Name | Description |
| --- | --- | --- |
| FR-1 | Data Input | The application must allow user to enter numerical values |
| FR-2 | Validation | The application must validate user's data and avoid incorrect results |
| FR-3 | Feedback   | The application must show user feedback on any success or failure of their actions with possible reason and recover options |
| FR-4 | Calculation | The application must calculate the result according to exact required formula |
| FR-5 | Mathematical failure | The application must show math failures or impossible operations and tell user where it went wrong |  
| FR-6 | Repeated Calculation | The application must allow to be re-used repeatedly in one |
| FR-7 | Interface            | The application must show easy-to-use, navigate and understand interface |
| FR-8 | Termination          | The application must show cleanly it's work done and let to terminate cleanly |

### 3.3 Performance and capacity

The calculation is quadratic in n for x ≥ 0 and linear in n for x < 0

### 3.4 Logical data storage

The input and output are separate plain-text files. The calculator keeps the current parameters and results in memory. Save the results to a file to keep them after closing the program.

### 3.5 Software system attributes

| Attribute | Requirement or constraint |
| --- | --- |
| Reliability | Check the parameters before calculating. Show input errors and report problems opening or writing files. |
| Availability | Run locally as long as the executable, a terminal and any files needed for the operation are available. |
| Maintainability | Keep code modular and split to functions |
| Portability | C++ compiler does let porting to any OS and architecture supported and app is designed to |

### 3.6 Operating environment

The calculator needs a computer that can run the compiled C++ program, with a terminal and keyboard. Reading or saving files also requires access to local storage.
