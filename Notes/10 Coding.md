[Learn Python in 59.001 seconds](https://www.youtube.com/watch?v=fabelAs_m08)
## What is a Program?
- Set of instructions to tell computer what to do
- Sequence of steps
- Use logic to control flow of steps / direction
## Programming Languages
- Syntax
	- Set of rules for language to follow
- Statements
- Symbols
- Capitalization / case-sensitivity
- Punctuation
- Comments
### Source Code vs Machine Code
- Programming languages are for people
- Machine language is for processors (binary)
- Computers can only understand machine code
- Machine code depends on specific computer architecture
- Machine code is OS dependent, not portable
### Compiled vs Interpreted
- Compilation faster than interpreted
#### Compilation
- Convert programming language into machine language
	- Source code -> machine code
- Processor can only understand / execute machine code
- Done by compiler
- Compiler turns code into binary / executable, so processor can read it
- Executables are OS dependent
	- Mac =/= Windows
	- Xbox =/= Playstation
- Must be ported first
	- Rewriting / recompiling for different platform
- Faster than interpreted languages
- Direct access to system resources
- C / C++
- Java???
- Go
#### Interpretation
- Done by interpreter
- Interpret code line by line
- Translation and execution happen simultaneously
- Platform independant
- Python, JavaScript, Ruby, Perl
- Platform independence, flexibility
- Less access to system resources
- Debugging
	- Code execution stops on line with error (Depending on language)
##### Scripting
- Interpreted languages also called scripting languages
- OS typically have own scripting language
	- Windows - PowerShell
		- Batch files - script containing commands to be executed in order
	- Linux - Bash
### Bytecode / Runtime code
- Java (JVM)
- Source code is converted into bytecode
	- Pre-compilation
- More portable than machine code, but not as fast
- Still must compile on host OS
- Bytecode must be compiled by runtime engine, JVM, turned into machine code
- Decouples source code and machine code
- Advantages
	- Portability
	- Security
	- Size
- Other examples
	- C#
[How Compilation Works in Java](https://medium.com/@alxkm/how-compilation-works-in-java-0ac4d1e95b99)

## Assembly Language
- Simplest human-readable programming language
	- Human-readable abstraction of machine code
	- Is a human convenience
- One of first programming languages created
- ASM - Architecture Specific Macros
- Mapping of human macros to machine code
- Written directly for CPU and hardware
	- Each Assembly language only works on a specific CPU architecture
- Does not need to be compiled or interpreted
- *Assembled*
- Low-level language
- Very close to binary / machine language
- Everything else built on top of assembly - high level languages
- Very fast
- Direct access to hardware
- Direct memory access
	- Registers
	- mov
- Speaks directly with kernel
- Niche
[Assembly Language in 100 Seconds](https://www.youtube.com/watch?v=4gwYkEK0gOk)
## Query Language
- Designed for databases
- Retrieve and manipulate data in database
- SQL
- Queries
	- Request for / Retrieval of specific data from db
	- Answer questions about data set
	- "How much product is in stock?"
	- "What was the weather for each day in January?"
- Searching 
## Markup Language
- Syntax specific document
	- Governs layout
- Not programming language
- Not Turing complete
	- No logic / can't make decisions
- HTML
	- HyperText Markup Language
- XML
	- Extensible Markup Language

[Turing Machines Explained](https://www.youtube.com/watch?v=dNRDvLACg5Q)

## Planning a Coding Project
### Considerations
- Keep in mind goal of program
- Identify problems before projects get too far along
- Flowcharts
- Consider user choices
- How will user interact with program?
- What will they see?
- What are the different possible outcomes?
### Flowcharts
- Programs can have different states
- Flowcharts help you see each possible state at each step of program
- Oval - Start or end
- Parallelogram - Input / output
- Diamond - Yes or no decision
- Rectangle - Process
- Arrow - Logical flow of program
 ![A flowchart for Rock-Paper-Scissors program.](https://cdn.testout.com/tech-plus-fc0-u71-en-us/en-us/resources/text/t_map_out_the_program_sequence/7371-1720628467453-tech__fig10.2.2.png)
[Problem Solving With Python](https://problemsolvingwithpython.com/09-Loops/09.04-Flowcharts-Describing-Loops/)

### Pseudocode
- Describing what code should do
- Plain / spoken human language
- Other people should be able to follow
- High-level
- Breaks big programs into smaller pieces
#### Algorithm
- Well-defined, specific process for specific problem
#### Constructs
- Show how steps of algorithm are controlled
##### SEQUENCE
- Tasks to execute in specific order
- One after other
- Input: READ, OBTAIN, GET
- Output: PRINT, DISPLAY, SHOW
- Compute: CALCULATE, COMPUTE, DETERMINE
- Initialize: SET, INIT
- Add: INCREMENT
- Subtract: DECREMENT
##### WHILE
- Loop, condition at beginning
- Repeated section of code
##### REPEAT-UNTIL
- Loop, condition at end
##### FOR
- Loop, condition iterates on pattern
- Iteration
- "For a certain number of times"
- "For each item in a list"
- Used when we expect to execute something predetermined number of times
##### IF-THEN-ELSE
- Conditional
- Changes flow / direction of code
##### CASE
- Generalized IF-THEN-ELSE
#### Operators
Relational operators:

- **=** and **==** mean "is equal to." This means it returns TRUE if both conditions are the same.
- **!=** means "is not equal to." For example, a true statement would be "100 != 5"
- **>** means "greater than." For example, a true statement would be "100 > 5"
- **<** means "less than." A true statement would be "5 < 100"
- **>=** means "greater than or equal to." A true statement would be either "100 >= 100" or "100 >= 95"
- **<=** means "less than or equal to." A true statement would be either "5 <= 5" or "5 <= 50"
#### Comments
- Explaining your code
- Not read by computer / not executable
- Communicating to other engineers

## Coding
### Variables
- Container for data, value
- Allows to use data later
- Reference -> value
#### Integer
#### Floating-Point
#### Array
- Multiple values
- Can be multi-dimensional
- 2D, matrix
#### Character
#### String

### Boolean Operators
#### Or
- ||
#### And
- &&
#### Xor
- ^
#### Not
- !
### Control Flow
#### Conditionals / Branching
- If-then-else
- Check if condition is met
- Boolean decision: only two possible outcomes
#### Loops
- Repeating the same sequence based on a condition
- While
- For
	- Iteration
	- Enumeration
	- Range
#### Functions
- Go to a different part of code
- Takes input(s) / gives output(s)
- Parameters
	- Used in function definition
- Arguments
	- Capture state of program
- Relinquish control
- Modularity
- Isolation
- Encapsulation
- Debugging
### Object-Oriented Programming
- Way to model real-world objects in code
#### Class
- Template for an object
#### Instance
- Manifestation of a class