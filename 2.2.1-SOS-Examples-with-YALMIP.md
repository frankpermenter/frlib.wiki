This page gives examples arising in the study of sums-of-squares polynomials, borrowing
code from the [YALMIP Wiki](http://users.isy.liu.se/johanl/yalmip/pmwiki.php?n=Examples.MoreSOS).  


Consider the following SOS program:

```MATLAB
x = sdpvar(1,1);
y = sdpvar(1,1);
z = sdpvar(1,1);
p = 12+y^2-2*x^3*y+2*y*z^2+x^6-2*x^3*z^2+z^4+x^2*y^2;

[sol,v,Q] = solvesos(sos(p));
```
Demonstrating p is a sum-of-squares amounts to solving a block-diagonal SDP with 7x7 and 2x2 blocks, where the block-diagonal structure arises from symmetries identified by YALMIP.  Executing the above script yields an (approximate) numerical solution:

```
Q{1}(1:7,1:7) = 

   12.0000  0.0000 -0.0000 -0.0008 -0.0001 -0.0266  0.0011        
    0.0000  1.0000  0.0001  1.0000 -0.0000 -0.0000 -1.0000         
   -0.0000  0.0001  0.0532  0.0001  0.0000 -0.0011 -0.0001         
   -0.0008  1.0000  0.0001  1.0000 -0.0000 -0.0000 -1.0000         
   -0.0001 -0.0000  0.0000 -0.0000  1.0000 -0.0000  0.0000         
   -0.0266 -0.0000 -0.0011 -0.0000 -0.0000  0.0002  0.0000        
    0.0011 -1.0000 -0.0001 -1.0000  0.0000  0.0000  1.0000        

Q{1}(8:9,8:9) =

    0.0016   -0.0001
   -0.0001    0.0000
```
Computing the eigenvalues of this solution reveals it is low rank:
```
eig(Q{1}) =

    0.0000
    0.0000
    0.0000
    0.0001
    0.0016
    0.0532
    1.0000
    3.0000
   12.0001
```
and suggests exact solutions have maximum rank three. Using frlib, we therefore expect to find at best a 3x3 reformulation, which is indeed found by executing the following:

```MATLAB
ops = sdpsettings('solver','frlib');
ops = sdpsettings(ops,'frlib.approx','dd');
[sol,v,Q] = solvesos(sos(p),[],ops);
...
-----------------------------------------------------------------
frlib: reductions found!
-----------------------------------------------------------------
  Dim PSD constraint(s) (original):  7 2 
  Dim PSD constraint(s) (reduced):   3 0 
```
Here, the 7x7 block has been reduced to a 3x3 block and the 2x2 block has been completely eliminated.
The above script solves this 3x3 SDP and reconstructs the following solution to the original 9x9 SDP:


```
Q{1}(1:7,1:7) = 

   12.0000       0       0       0       0       0       0    
         0  1.0000       0  1.0000       0       0 -1.0000 
         0       0       0       0       0       0       0    
         0  1.0000       0  1.0000       0       0 -1.0000 
         0       0       0       0  1.0000       0       0  
         0       0       0       0       0       0       0 
         0 -1.0000       0 -1.0000       0       0  1.0000 

Q{1}(8:9,8:9) =

         0      0
         0      0
```
which we see is of significantly higher quality.

We can find similar reductions for a much larger example also available from the [YALMIP Wiki](http://users.isy.liu.se/johanl/yalmip/pmwiki.php?n=Examples.MoreSOS).  Consider the following SOS program:

```MATLAB
x = sdpvar(1,1);
y = sdpvar(1,1);
z = sdpvar(1,1);
w = sdpvar(1,1);
p = 8*x^6*w^6*y^2+4*z^4*y^8*x^2+4*z^4*y^4*x^4+8*z^4*y^6*x^2+...
4*x^8*w^6*y^2+4*z^4*y^4*x^2+4*z^6*y^8*x^2+8*y^2*x^6*w^4+...
4*x^4*y^4*w^4-2*x^6*y^6-16*z^4*y^4*x^4*w^2-16*z^4*y^4*x^2*w^4-...
20*z^4*y^4*x^6*w^2-24*z^4*y^4*x^6*w^4+12*z^4*y^6*x^2*w^2-...
8*z^4*y^6*x^2*w^4+4*z^4*y^6*x^4*w^2-24*z^4*y^6*x^4*w^4-...
16*z^4*y^6*x^6*w^2-40*z^4*y^4*x^4*w^4-4*z^4*y^2*x^2*w^2-...
8*z^4*y^2*x^2*w^4-12*z^4*y^2*x^4*w^2-16*z^4*y^2*x^4*w^4-...
12*z^4*y^2*x^6*w^2-8*z^4*y^2*x^6*w^4-4*z^4*y^2*x^8*w^2-...
16*z^4*y^6*x^6*w^4+8*z^4*y^8*x^2*w^2+12*z^4*y^8*x^4*w^2-...
6*y^2*x^6*z^2*w^2-2*y^2*x^8*z^2*w^2-14*x^4*y^4*z^2*w^2-...
6*x^2*y^4*z^2*w^2-6*x^4*y^2*z^2*w^2-6*x^2*y^6*z^2*w^2-...
10*x^4*y^6*z^2*w^2-10*y^4*x^6*z^2*w^2-2*x^2*y^8*z^2*w^2-...
20*x^6*y^6*z^2*w^2+6*y^4*x^8*z^2*w^2+6*x^4*y^8*z^2*w^2+...
12*z^2*w^4*y^2*x^6-12*z^2*w^4*x^2*y^4-16*z^2*w^4*x^4*y^4+...
4*z^2*w^4*x^6*y^4-12*z^2*w^4*x^2*y^6-20*z^2*w^4*x^4*y^6+...
8*z^2*w^4*x^8*y^2+4*x^4*y^2*w^4+x^4*w^4+2*x^6*w^4+x^8*w^4+...
z^4*y^4+2*z^4*y^6+z^4*y^8+x^8*y^4+x^4*y^8+8*x^6*y^4*w^4+4*x^8*y^2*w^4+...
8*z^4*y^6*x^4+6*z^4*y^8*x^4-4*z^4*y^6*x^6+2*z^4*y^4*x^8+...
3*z^4*y^4*w^2+2*z^4*y^4*w^4+6*z^4*y^6*w^2+4*z^4*y^6*w^4+...
3*z^4*y^8*w^2+2*z^4*y^8*w^4-6*x^6*y^6*z^2+3*y^4*x^8*z^2+...
3*x^4*y^8*z^2-6*x^6*y^6*w^2+3*x^8*y^4*w^2+3*x^4*y^8*w^2+...
3*z^2*w^4*x^4+6*z^2*w^4*x^6+3*z^2*w^4*x^8+2*z^4*w^4*x^4+...
4*z^4*w^4*x^6+2*z^4*w^4*x^8-16*z^2*w^4*x^6*y^6-4*z^2*w^4*x^2*y^8+...
12*z^2*w^4*x^8*y^4-4*x^2*w^4*y^2*z^2-2*x^2*y^2*z^2*w^2+...
8*x^8*y^4*z^2*w^6-4*x^6*w^4*y^6+6*x^8*w^4*y^4+2*x^4*w^4*y^8+...
2*x^4*z^2*w^6+2*y^4*z^6*w^2+y^4*z^6+x^4*w^6+2*y^6*z^6+4*x^4*y^8*z^6+...
4*x^8*y^4*w^6+4*x^2*y^4*z^6+8*x^2*y^6*z^6+4*x^4*y^4*z^6+...
2*y^8*z^6*w^2+8*x^6*w^6*y^4+4*x^4*w^6*y^2+4*x^4*w^6*y^4+...
2*x^8*w^6*z^2+8*x^4*y^8*z^6*w^2+8*x^2*y^4*z^6*w^2+16*x^2*y^6*z^6*w^2+...
8*x^4*y^4*z^6*w^2+16*x^6*w^6*y^4*z^2+8*x^8*w^6*y^2*z^2+...
8*x^4*w^6*y^4*z^2+8*x^4*w^6*y^2*z^2+16*x^6*w^6*y^2*z^2+...
y^8*z^6+2*x^6*w^6+x^8*w^6+4*x^6*w^6*z^2+16*x^4*y^6*z^6*w^2+...
8*z^6*y^6*x^4+4*z^6*y^6*w^2+8*x^2*y^8*z^6*w^2

ops = sdpsettings('solver','frlib');
ops = sdpsettings(ops,'frlib.approx','dd');

[sol,v,Q] = solvesos(sos(p),[],ops);
```

Reductions found by frlib are reported below:
```
--------------------------------------------------------------------
frlib: reductions found!
--------------------------------------------------------------------
Dim PSD constraints (original): 17 8 8 9 11 8 6 7 11 6 8 7 11 7 7 6 
Dim PSD constraints (reduced):  12 5 5 6 7 6 5 3 7 5 6 3 9 4 4 5 
```
