

Install cmake (version 3.5.1 or later)

Install C++ (version 4.9.2 20150212 or later to support C++14)

Install P-log2.0:
1. Clone this repository:` git clone --recursive https://github.com/iensen/plog2.0/`
2. Install the prerequisites: 

    (a) Tbb library 
    (b) Python 2.7 library 
To install the libraries in Debian Linux or Ubuntu, run:
```bash
    sudo apt-get install libtbb-dev
    sudo apt-get install python-dev
```

3. Go to the repository root: (plog2.0 folder).
4. Run cmake .
5. Run make
6. Find the binary file named plog1 in the current folder