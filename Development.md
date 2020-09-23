In the [demo](../Demo), we have learned that ABC is composed of various commands.
You are required to add your own commands to finish the tasks in PAs.

We also need to understand basic data structures used in ABC, such as `Abc_Ntk_t` and `Abc_Obj_t`.
They are used to model logic networks and gates.
  
We provide an example command as a starting point for you to get familiar with ABC.
It iterates the nodes in a network and prints the information.

Some selective topics that might be used in PAs are listed at the end.
This page will be updated when additional information is required.

Please visit the following pages for more details.

## Content

- [Add a new command](https://github.com/berkeley-abc/ext-hello-abc/blob/master/README.md)  
- [Basic data structure](https://github.com/NTU-ALComLab/LSV-PA/blob/master/src/base/abc/abc.h)  
- [An example command](https://github.com/NTU-ALComLab/LSV-PA/blob/master/src/ext-lsv/lsvCmd.cpp)  
    - Demonstrating how to iterate a circuit and print the information of gates
- [SOP operations](https://github.com/NTU-ALComLab/LSV-PA/blob/master/src/base/abc/abcSop.c)  
    - How is an SOP stored?
    - How to iterate through cubes in an SOP?