![ANSNA Overview](https://user-images.githubusercontent.com/8284677/45949897-837be000-bfcb-11e8-87e6-4358bc9e68ae.png)

The system performs atomic operation steps, under attentional control, to compose and decompose sequences.


**Input**: https://github.com/patham9/ANSNA/wiki/Input

**Attention buffer**: A fixed-size priority queue, ordering tasks according to their **Attention Value**.

**Concepts**: A fixed-size priority queue, ordering concepts, named by SDR's according to their **Attention Value**.

Overall working cycle example: https://github.com/patham9/ANSNA/wiki/Working-cycle

**Action**: A fixed procedure triggered by the derivation of a goal of high desire value that got processed in its concept.

**Inference**:
```
Revision:
{Precondition or Postcondition belief a., Precondition or Postcondition belief a.} |- 
 Precondition or Postcondition belief a.

Deduction:
{Event task a., Postcondition belief <a =/> b>.} |- Derived event task b.
{Event task b!, Precondition belief <a =/> b>.} |- Derived event task a!
SDRMatch (https://github.com/patham9/ANSNA/wiki/SDRInheritance-for-matching,-and-its-truth-value)

Induction:
{Event task a., Event belief b.} |- Precondition and Postcondition belief <a =/> c>.

Abduction:
{Event task b., Precondition belief <a =/> b>.} |- Derived event task a.
{Event task a!, Precondition belief <a =/> b>.} |- Derived event task b!

Intersection:
{Event task a., Event belief b.} |- Derived event task (&/,a,b).


```


