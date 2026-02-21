# Circuit Delay Shortest Path

This small command-line tool computes the shortest total delay between two gates in a digital circuit. The program reads a set of input files that describe gates, their types, and the connections (with delays) between them, then prints the total delay and the ordered list of gates on the shortest path.

## Build / Setup (Windows)

### Option 1
Manual compile (if you have gcc/g++ installed):

```
gcc -o programm connection.c gate.c type.c programm.c -Wall
```

or for C++ source:

```
g++ -o programm connection.cc gate.cc type.cc programm.cc -Wall
```

### Option 2
Chocolatey + MinGW:
1. Install Chocolatey: https://chocolatey.org/install
2. Install MinGW: `choco install mingw -y`
3. Open a new PowerShell, go to the folder containing the `C` or `C++` makefile and run:
   ```
   mingw32-make
   ```

## Usage

```
programm gate.dat connection.dat type.dat function.dat gateid1 gateid2
```

Example:

```
programm gate.dat connection.dat type.dat function.dat 6 10
```

The program prints the total delay and all intermediate gates with their delays in the correct traversal order.

## Cleanup
 To clean up the compiled executable and object files, you can run:
```
mingw32-make clean
```