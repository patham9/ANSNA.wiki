( TODO decide which treatment is better, what this page describes, or what I worked out in Shenzhen: https://user-images.githubusercontent.com/8284677/64956756-dacd2d00-d87a-11e9-87e3-77808dfcd3b8.jpg )


To support identity mapping, that is, as a special case, associating the common property between the right and left sample
as a reason for the happening satisfaction, OpenNARS introduces dependent variables:
```
<{right} --> [A1]>. :|:
<{left} --> [A1]>. :|:
<{SELF} --> [satisfied]>. :|:
|- (intersection then deduction)
<(&/,<{left} --> [#1]>,<{right} --> [#1]>) =/> <{SELF} --> [satisfied]>>.
```

In ANSNA dependent variables can be realized differently:
```
left=     0101000
right=    0010010
A1=       1000100
rightA1=  1010110
leftA1=   1101100
```
Observed sequence:
```
leftA1
rightA1
satisfied
```
leading to hypothesis:
```
(&/,1010110,1101100) =/> satisfied
```
specific version by or-ing the bits (permutation left out of the picture for now):
```
(&/,rightA1,leftA1) =/> satisfied
1111110 =/> satisfied
```
general version:
```
(&/,right#1,left#1) =/> satisfied
xpspxsx =/> satisfied
```
For a new ```c=(&/,a,b)``` to match the precondition of this implication:

p needs to be 1 in b,

s needs to be 1 in a,

in c, x can be either 0 in a and b, or 1 in a and b both.

So it almost is, as if all the "x"-bits together act as the variable SDR part in the SDR's a and b, which has to be the same in both a and b to match the precondition.

Note: Not yet implemented, not yet thought to the end.
