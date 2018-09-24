![ANSNA Overview](https://user-images.githubusercontent.com/8284677/45951516-b88b3100-bfd1-11e8-8ef7-ba3da35c67a9.png)
The system performs sequence formation steps, under attentional control, which then become concepts. These concepts try to predict other sequences based on the observation of its own sequence: For instance, concept **a** becomes a predictor for event **b**, so that after repeatedly observing **ab**, concept **a** will predict the occurrence of **b** after the observation of **a**, based on the within concept **a**, by Induction and Revision built predictive hypothesis ***a =/> b***. This can be seen as some kind of **Inference** too. Here, derived sequences feed back to the attention buffer, while a predictive hypothesis **a =/> b** directly goes back to **a**. The sequences (with 1-ary sequences as special case), are however not terms like in OpenNARS, instead they are represented as a Sparse Distributed Representations (SDR). This allows the system to see new sequences as a special case of others with little resource effort, leading to the creation and usage of a taxonomy within the memory, almost for free.

Since events can be goals, the knowledge ***a =/> b*** can also be used backwards by the concept, to generate goal **a!** based on goal **b!** as a form of Deduction. For this purpose, **a =/> b** is also going back to **b**, which makes the green links in the diagram look special.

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


