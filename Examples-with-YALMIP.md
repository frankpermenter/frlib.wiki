We consider examples arising in the study of sums-of-squares polynomials, borrowing
code from '[YALMIP SOS Tutorial](http://users.isy.liu.se/johanl/yalmip/pmwiki.php?n=Examples.MoreSOS)

```MATLAB
x = sdpvar(1,1);
y = sdpvar(1,1);
z = sdpvar(1,1);
p = 12+y^2-2*x^3*y+2*y*z^2+x^6-2*x^3*z^2+z^4+x^2*y^2;

ops = sdpsettings('solver','frlib');
ops = sdpsettings(ops,'frlib.useQR',1);
ops = sdpsettings(ops,'frlib.approx','dd');

[sol,v,Q] = solvesos(sos(p),[],ops);
```