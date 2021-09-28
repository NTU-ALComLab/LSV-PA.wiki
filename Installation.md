We refer to the [readme](https://github.com/berkeley-abc/abc/blob/master/README.md) of ABC for the installation instructions.

You might need to install some additional libraries such as `libreadline-dev`.

After ABC is successfully installed, you can execute the binary and it will show you a command prompt like:
```
UC Berkeley, ABC 1.01 (compiled Sep 21 2020 17:08:58)
abc 01>
```

You can type in command `help` to display all commands:
```
abc 01> help
      Welcome to ABC compiled on Sep 21 2020 17:08:54!

ABC9 commands:
 &acec            &add1hot         &anorm           &append         
 &atree           &b               &back_reach      &bcore          
 &bidec           &blut            &bmc             &bmci           
 &bmcs            &cec             &cexinfo         &cfraig         
 &cfs             &chainbmc        &choice          &cof            
 &compare         &cone            &cycle           &dc2            
 &dch             &decla           &deepsyn         &demiter
...
```

If you want to know what a specific command does, you can type in the command and add a flag `-h`. ABC will give you a short description of the given command and list out all the available arguments. Here's an example of the help page of the command `strash`.
```
abc 01> strash -h
usage: strash [-acrih]
	        transforms combinational logic into an AIG
	-a    : toggles between using all nodes and DFS nodes [default = DFS]
	-c    : toggles cleanup to remove the dagling AIG nodes [default = all]
	-r    : toggles using the record of AIG subgraphs [default = no]
	-i    : toggles complementing the POs of the AIG [default = no]
	-h    : print the command usage
```

You can type command `quit` to end the program.

