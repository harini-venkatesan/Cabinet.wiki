## Introduction

FUSE (Filesystem in Userspace) is used as an interface to export our Cabinet peer-to-peer filesystem to the Linux kernel. This filesystem is able to perform the following commands:
1. Read the contents of a directory using `ls`
2. Move to another directory using `cd`
3. Make a new directory using `mkdir`
4. Make a file using `>`
5. Read and write into files using `echo` and `cat`
6. Remove files and directories `rm`
7. Rename files 

## Fuse operations

Cabinet uses [fuse_operations()](http://libfuse.github.io/doxygen/structfuse__operations.html) as the filesystem operations from [libfuse](https://github.com/libfuse/libfuse). In order to make our distributed hash table communicate with our filesystem, we FUSE functions, and from within called the appropriate dht functions. The FUSE functions used to implement the Cabinet filesystem are: 

1. `p2pgetattr`: This functions gets the file attributes for all files and folders in our filesystem. 
2. `p2preaddir`: This function reads the contents of the current directory. It checks to see if the directory does not exist, and raises an error. Else, it calls `dht_readdir()` with the file path, which returns a vector of string. It passes in these strings in to the buffer, which outputs the contents of the directory on the terminal. 
3. `p2pmkdir`: This function creates a new directory. It simply calls `dht_mkdir()` from within. 
4. `p2prmdir`: This function removes a directory. It performs necessary error checking and simply calls `dht_rm()` from within.
5. `p2prm` : This function removes a file. Similarly, it performs error checking and calls `dht_rm()` from within. 
6. `p2pcreate`: This function creates and opens a file. It checks if the file does not exist,then creates it with the specified mode, and then opens using `dht_create()`.
7. `p2pread` : This function reads the contents of a file. It performs `dht_read()` and returns to buf.Read should return exactly the number of bytes requested except on EOF or error, otherwise the rest of the data will be substituted with zeroes.
8. `p2pwrite`: This function writes into a file. Write should return exactly the number of bytes requested except on error. 
9. `p2prename`: This function renames a file. 

The wiki page for the corresponding dht functions for the above FUSE functions can be found [here](https://github.com/harini-venkatesan/Cabinet/wiki/DHT-Functions). These functions are defined in [`p2p.cpp`](https://github.com/harini-venkatesan/Cabinet/blob/test-fuse/p2p.cpp). 

## Fuse C++14 Dispatcher

Since libfuse is built using C and our filesystem is built on C++14, a [fuseDispatcher](http://www.circlesoft.com/fusecpp.h) was used for compiler translation. 