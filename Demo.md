Consider an one-bit full adder in the [blif format](https://www.cse.iitb.ac.in/~supratik/courses/cs226/spr16/blif.pdf):
```
.model full_adder
.inputs a b c-in
.outputs sum c-out
.names a b c-in sum #sum=XOR(a,b,c-in)
100 1
010 1
001 1
111 1
.names a b c-in c-out #c-out=MAJ(a,b,c-in)
11- 1
1-1 1
-11 1
.end
```

We can read the circuit into ABC and print its basic statistics:
```
abc 01> r lsv/full_adder.blif 
abc 02> ps
full_adder                    : i/o =    3/    2  lat =    0  nd =     2  edge =      6  cube =     7  lev = 1
```

We can also visualize the circuit by command `show` (packages `graphviz` and `gv` required):

![full adder](https://github.com/NTU-ALComLab/LSV-PA/blob/master/lsv/full_adder.png)