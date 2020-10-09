There are several ways to add new commands.
We recommend students to follow this [readme](https://github.com/berkeley-abc/ext-hello-abc) to create an external package for the new commands.

You can refer to the following code snippet:

https://github.com/NTU-ALComLab/LSV-PA/blob/4c4611ea179a05c5c42a02bdeb0ca8f7bd7a4041/src/ext-lsv/lsvCmd.cpp#L7-L17

In short, we have to create an object of type `Abc_FrameInitializer_t` whose data members point to functions `init` and `destroy`.
The function `init` will add commands to the frame (`Abc_Frame_t`).
The function `destroy` will be called before the external package is shut down.

The best thing about this method is that you don't need to change other parts of ABC except your own package.
It is more flexible and less error-prone for beginners.

### Implementing commands for the PAs

Note that there is no restriction on how to implement the commands for the PAs.
You can define new functions or new classes in new files.
Although strongly discouraged, you can even modify existing functions or classes to meet your needs.

However, if you create a new file in an external package, you might notice that `git` does not track those files.
This observation was pointed out in this [issue](https://github.com/NTU-ALComLab/LSV-PA/issues/75).
The reason is that the `.gitignore` file of ABC ignores external packages under path `src/ext*`.

To force `git` to track the new files, use `git add -f <new files>`.
You also have to append the names of the new files to file `module.make` so as to compile them.