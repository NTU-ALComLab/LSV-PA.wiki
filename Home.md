Welcome to the LSV-PA wiki!

Here we document basic knowledge (or pointers to those information) about ABC.

It is not intended to be a comprehensive tutorial, but will cover most of the necessary information for LSV PAs.

## ABC Tutorial
- [Installation](https://github.com/NTU-ALComLab/LSV-PA/blob/master/README-abc.md)
- Demo
- [External package](https://github.com/berkeley-abc/ext-hello-abc/blob/master/README.md)  
- [Basic data structure](https://github.com/NTU-ALComLab/LSV-PA/blob/master/src/base/abc/abc.h)  
- [An example command](https://github.com/NTU-ALComLab/LSV-PA/blob/master/src/ext-lsv/lsvCmd.cpp)  
    - Demonstrating how to iterate a circuit and print the information of gates
- Circuit file format:  
    - [blif](https://course.ece.cmu.edu/~ee760/760docs/blif.pdf)
- Command `show` requires:  
    - `sudo apt install graphviz`
    - `sudo apt install gv`
- [SOP operations](https://github.com/NTU-ALComLab/LSV-PA/blob/master/src/base/abc/abcSop.c)  
    - How is an SOP stored?
    - How to iterate through cubes in an SOP?