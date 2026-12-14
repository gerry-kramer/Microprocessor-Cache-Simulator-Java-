# Microprocessor Simulator with Cache Implementation (Java)

### Created by Gerard (Gerry) Kramer for CDA3100 (Computer Organization and Architecture) at FSU
### Submitted Fall 2023
### Grade received: 100

## Overview

This project is a microprocessor simulator with cache implementation. The microprocessor simulates instructions for a custom architecture created and used specifically for the CDA3100 course at FSU (LC3100).

## Technologies Used

- Java
- Custom instruction parsing and memory simulation
- File I/O and CLI arguments

## Key Features

- Simulates a memory hierarchy with cache behavior
- Supports configurable cache parameters (block size, number of sets, blocks per set)
- Parses a .mc file of machine code instructions and simulates memory transfers
- Outputs cache hits/misses and word transfers

## How to Run

Make sure your machine has a full JDK installed before running.

```bash
gcc LC3101a.c -o LC3101a # compiles the assembler
./LC3101a <FILENAME>.asm <FILENAME>.mc # runs the assembler
# to convert assembly code into machine code
javac Cache_Simulate.java # compiles the cache simulator
java Cache_Simulate <FILENAME>.mc <BLOCK_SIZE_IN_WORDS> <NUMBER_OF_SETS> <BLOCKS_PER_SET>
# runs the cache simulator and outputs operations to the terminal
```

## Screenshots

Terminal commands & output example

![Terminal commands & output example](images/terminal_output_example.png)

## File Overview

- `Cache_Simulate.java` – Main simulation logic for cache and memory interaction
- `machineCode.mc` – Sample machine code file for testing
- `.asm files` – Original assembly test cases
- `LC3101a.c` - Assembler file for converting assembly into machine code (created by FSU professor Gary Tyson)

## Disclaimer

This project was created based around a custom architecture used specifically for this class (LC3100). The assembler that the professor provided to convert the assembly instructions into this proprietary machine code was previously lost. The .c file for the assembler that once was lost in previous commits has now been located and added to the repository. I will update the usage for the project in the near future.

## Note on Repository

This repository was imported from one of my personal backup locations. As such, it contains no version control or commit logs. All code present in this repository is either my own original work or allowed starter code as provided by the professor.

## License

This project was created as part of an academic course. It is not licensed for reuse in commercial or production settings. Educational use is permitted with attribution.
