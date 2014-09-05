The latest development branch of YALMIP interfaces directly with frlib.  To use it, simply specify
it as your solver of choice, e.g.:

```Matlab
    sdpvar y1 y2 y3 y4
    Constraint = [-y1+1 y2 0 0;
                   y2 y1-1 0 0;
                   0  0 y3 0;
                   0  0 0 y4]>=0;
    Objective = y1+y2+y3+y4
   
    ops = sdpsettings('solver','frlib');
    stats = solvesdp(Constraint,Objective,ops);
```

Upon execution, frlib will report reductions in problem size.  The above example results in conversion of a 4x4 semidefinite constraint into a 2x2, as reported below:
constraint
```
***frlib: reductions found!*** Size of PSD constraint(s):
	Before:	4 
	After:	2 
```