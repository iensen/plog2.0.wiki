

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

To install the libraries in Centos Linux, run:
```bash
    sudo yum install tbb-devel
    sudo yum install python-devel
```

3. Go to the repository root: (plog2.0 folder).
4. Run cmake . (or cmake3, dependending on the version you have.)
5. Run make
6. Find the binary file named plog2 in the current folder

Steps 3-6 can also be accomplished using <a href="https://www.jetbrains.com/?from=Plog"> Clion IDE developed by Jetbrains</a>. Use File->Open. Choose the folder from Plog containing CMakeLists.txt.
Then choose configuration named "plog2" and build the project. 


We have verified that the above instructions work in Ubuntu 18.04, and 
centos-release-7-7.1908.0.el7.centos.x86_64,