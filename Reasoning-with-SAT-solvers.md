## Key Questions and APIs
1. How to obtain an AIG circuit (`Aig_Man_t`) from a network (`Abc_Ntk_t`)?  
- Method `Abc_NtkToDar()` derives an equivalent `Aig_Man_t` (global AIG circuit) from an `Abc_Ntk_t` network.
- It does not change the original `Abc_Ntk_t`. On the other hand, method `Abc_NtkToAig()` changes the representation of a node in `Abc_Ntk_t` to AIGs.

2. How to derive a CNF formula (`Cnf_Dat_t`) which describes an AIG circuit?  
- Method `Cnf_Derive()` encodes the behavior of an `Aig_Man_t` as a CNF formula `Cnf_Dat_t`.
- It has some optimizations to derive compact formulas. It does not literally convert each AIG node to clauses.

3. How to manipulate a CNF formula (e.g., create a fresh copy of a CNF formula)?  
- Method `Cnf_DataDup()` duplicates a CNF formula.
- Method `Cnf_DataLift()` increments variables in a formula by the specified number.
- To create a fresh copy, first duplicate the original CNF formula and lift its variables.

4. How to initialize an SAT solver (`sat_solver`)?
5. How to manipulate an SAT solver (e.g., create variables, add clauses, solve with assumptions, etc)?
6. How to obtain the variable allocated for a specific gate in the AIG circuit?

To answer the above questions, command `dsat` is a good starting point.
