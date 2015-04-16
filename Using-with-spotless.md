To use with spotless, add '@spot_frlib' as your second argument to minimize, e.g.:

```Matlab
x = msspoly('x',2);

f = -[ x(2) ; (1-x(1).^2)*x(2) - x(1) ];
P = [15,-5;-5,10];
V = x'*P*x;
Vdot = diff(V,x)*f;

degMult = 0:2;

prg = spotsosprog;
prg = prg.withIndeterminate(x);
[prg,rho] = prg.newFree(1);

lmonom = monomials(x,degMult);
[prg,l] = prg.newFreePoly(lmonom);

s1 = l*Vdot + (x'*x)*(V-rho);
prg = prg.withSOS(s1);

sol1 = prg.minimize(-rho,@spot_frlib);
```