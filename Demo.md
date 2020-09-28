## Outline
In this demo, we will show: 
- how to read a circuit by command `read`
- print its statistics by command `print_stats`
- visualize the circuit by command `show`
- transform the circuit into an **and-inverter graph** (AIG) by command `strash`
- simplify the AIG by command `fraig`
- check the equivalence of two circuits by command `cec` 

## Demonstration
Consider an [one-bit full adder](https://github.com/NTU-ALComLab/LSV-PA/blob/master/lsv/example/full_adder.blif) in the [blif format](https://www.cse.iitb.ac.in/~supratik/courses/cs226/spr16/blif.pdf):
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
abc 01> read lsv/example/full_adder.blif 
abc 02> print_stats
full_adder                    : i/o =    3/    2  lat =    0  nd =     2  edge =      6  cube =     7  lev = 1
```

We can also visualize the circuit by command `show` (packages `graphviz` and `gv` required):

![full adder](https://github.com/NTU-ALComLab/LSV-PA/blob/master/lsv/example/full_adder_logic.png)

We can `strash` the full adder into an **and-inverter graph** (AIG), and simplify it by `fraig`:
```
abc 01> read lsv/example/full_adder.blif 
abc 02> strash
abc 03> print_stats
full_adder                    : i/o =    3/    2  lat =    0  and =     11  lev =  4
abc 03> fraig
abc 04> print_stats
full_adder                    : i/o =    3/    2  lat =    0  and =      8  lev =  4
```
Observe that the number of AND gates is reduced by 3.

The AIG after `strash`:

![strash](https://github.com/NTU-ALComLab/LSV-PA/blob/master/lsv/example/full_adder_strash.png)

The simplified AIG after `fraig`:

![fraig](https://github.com/NTU-ALComLab/LSV-PA/blob/master/lsv/example/full_adder_fraig.png)

We could check the equivalence between the simplified full adder and the original one by command `cec`:
```
abc 01> read lsv/example/full_adder.blif 
abc 02> strash
abc 03> print_stats
full_adder                    : i/o =    3/    2  lat =    0  and =     11  lev =  4
abc 03> fraig
abc 04> print_stats
full_adder                    : i/o =    3/    2  lat =    0  and =      8  lev =  4
abc 04> cec lsv/example/full_adder.blif 
Networks are equivalent.  Time =     0.02 sec
```