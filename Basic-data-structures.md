In the following we list the data structures that will probably be used in the PAs.

`Abc_Frame_t`: command registration, store the current network, etc

`Abc_Ntk_t`: model a logic network

`Abc_Obj_t`: model a logic gate

**Rule of Thumb**: Always try to use the provided APIs to operate these objects!

You can find many useful APIs in this [file](https://github.com/NTU-ALComLab/LSV-PA/blob/master/src/base/abc/abc.h).

Notice that there are many [iterators](https://github.com/NTU-ALComLab/LSV-PA/blob/4c4611ea179a05c5c42a02bdeb0ca8f7bd7a4041/src/base/abc/abc.h#L443-L542) to increase the readability of your code.