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


### Functional Requirements

| ID | Title | Type | Priority | Source | Description | Preconditions | Inputs | Expected Result | Acceptance Criteria |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | Data Input | Functional | High | User | The system shall allow the user to enter numerical values required for the formula calculation. | The application is running and the data input option is selected. | `x_start`, `x_end`, `step`, `n` | Entered values are received and passed for validation. | 1. Request all required parameters.<br>2. Indicate the expected data type for each parameter.<br>3. Receive numerical values through the console.<br>4. Pass entered values for validation. |
| FR-02 | Validation | Functional | High | User | The system shall validate user input to prevent calculations based on invalid data. | The user has entered the required parameters. | User-provided numerical values. | Valid data is accepted, while invalid data is rejected with an appropriate explanation. | 1. Verify the data type of each parameter.<br>2. Verify that values satisfy the permitted constraints.<br>3. Reject invalid input.<br>4. Allow the user to correct invalid values.<br>5. Prevent calculation until all required input is valid. |
| FR-03 | Feedback | Functional | High | User | The system shall provide feedback regarding the success or failure of user actions, including possible reasons and recovery options. | The user has performed an action within the application. | User actions and operation results. | The user receives clear and relevant feedback regarding the performed action. | 1. Inform the user about successfully completed operations.<br>2. Display an appropriate message when an operation fails.<br>3. Explain the reason for failure whenever possible.<br>4. Provide available recovery options. |
| FR-04 | Calculation | Functional | High | Customer | The system shall calculate results according to the specified mathematical formula and validated input parameters. | All required input parameters have been successfully validated. | `x_start`, `x_end`, `step`, `n` | The system calculates and displays the corresponding value of `y` for each applicable value of `x`. | 1. Begin calculation at `x_start`.<br>2. Calculate `y` according to the specified formula.<br>3. Increment `x` according to `step`.<br>4. Do not calculate values outside the specified range.<br>5. Include `x_end` if it is reached.<br>6. Display calculation results. |
| FR-05 | Mathematical Failure Handling | Functional | High | User | The system shall detect and report mathematically undefined or impossible operations encountered during calculation. | The calculation process has been initiated. | Validated parameters and intermediate calculation values. | Mathematical failures are detected and reported without presenting invalid results as valid ones. | 1. Detect division by zero where applicable.<br>2. Detect operations outside their mathematical domains.<br>3. Detect non-finite calculation results.<br>4. Identify the failed operation and corresponding value of `x` whenever possible.<br>5. Handle failures without unexpected termination. |
| FR-06 | Repeated Calculation | Functional | Medium | User | The system shall allow the user to perform multiple calculations within a single application session. | A calculation has been completed or interrupted. | User selection and new calculation parameters. | The user can initiate another calculation without restarting the application. | 1. Provide an option to perform another calculation.<br>2. Allow the user to enter new parameters.<br>3. Reset previous calculation state where necessary.<br>4. Perform the new calculation independently of previous calculations. |
| FR-07 | User Interface | Functional | Medium | User | The system shall provide a console-based interface that allows the user to navigate and access available functionality. | The application has been launched. | Menu selections and user commands. | The user can navigate the application and access its functionality through the provided menus. | 1. Display available menu options.<br>2. Provide descriptive labels for each option.<br>3. Allow the user to select available operations.<br>4. Handle invalid menu selections.<br>5. Display input prompts and calculation results in a structured format. |
| FR-08 | Termination | Functional | Medium | User | The system shall allow the user to terminate the application in a controlled manner. | The application is running. | User selection of the termination option. | The application completes its termination procedure and exits normally. | 1. Provide an exit option.<br>2. Recognize the user's termination request.<br>3. Display a termination message.<br>4. Release allocated resources where applicable.<br>5. Terminate without unexpected errors. |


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
