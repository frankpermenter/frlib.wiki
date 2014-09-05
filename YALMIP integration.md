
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

```
***frlib: reductions found!*** Size of PSD constraint(s):
	Before:	4 
	After:	2 
```