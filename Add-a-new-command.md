There are several ways to add new commands.
We recommend students to follow this [readme](https://github.com/berkeley-abc/ext-hello-abc) to create an external package for the new commands.

You can refer to the following code snippet:

https://github.com/NTU-ALComLab/LSV-PA/blob/4c4611ea179a05c5c42a02bdeb0ca8f7bd7a4041/src/ext-lsv/lsvCmd.cpp#L7-L17

The best thing about this method is that you don't need to change other parts of ABC except your own package.
It is more flexible and less error-prone for beginners.