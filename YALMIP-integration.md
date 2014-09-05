The latest development branch of YALMIP interfaces directly with frlib.  To use frlib within YALMIP, first
install frlib.  Then, specify it as your solver of choice within your YALMIP script as is done in the following example:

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

Upon execution, frlib will report reductions in problem size.  For the above example, frlib reports the following:
```
-------------------------------------------------------------------------
frlib: reductions found! Size of PSD constraint(s):
-------------------------------------------------------------------------
	Before:	4 
	After:	2 
```
indicating a 4-by-4 semidefinite constraint was converted into a 2-by-2 semidefinite constraint.
