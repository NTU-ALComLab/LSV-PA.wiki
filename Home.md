Welcome to the LSV-PA wiki!

Here we document necessary information (or pointers to the information) about ABC in order to complete the programming assignments.

## Content
- [Installation](https://github.com/NTU-ALComLab/LSV-PA/blob/master/README-abc.md)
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