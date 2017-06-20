Welcome to the plog2.0 wiki!

Links:

[Source Code](https://github.com/iensen/plog2.0)

[Program Examples](https://github.com/iensen/plog2.0/tree/master/plogapp/tests)

Installation Instructions

Install cmake (version 3.5.1 or later)

Install C++ (version 5.4.0 or later)

Install P-log2.0:
1. Clone this repository:` git clone --recursive https://github.com/iensen/plog2.0/`
2. Install the prerequisites: 

    (a) Tbb library (libtbb-dev in debian linux)

    (b) Python 2.7 library (python-dev)

3. Go to the repository root: (plog2.0 folder).
4. Run cmake .
5. Run make
6. Find the binary file named plog1 in the current folder


Running Instructions
To run a program stored in file program.plog (any other file name and extension will work as well), run the solver:

` plog1 program.plog `

A manual on the new language syntax will be added soon.
The solver is currently under development and may contain bugs.
Please email them to me: evgenii.balai[at]ttu.edu
 

