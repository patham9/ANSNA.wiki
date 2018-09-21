Example: Sequence a b a (each "atomic" SDR's)
To get a better idea of what goes on in the background, we will treat the event's SDR's as NARS-like term ID's to make the example easier to follow. That is, because in ANSNA matching of events to concepts is not true/false, "match" or "no match", instead multiple concepts can potentially match the event with reasonable overlap, as explained in more detail after the example.

1. Event ```a.``` comes into the system:
---------------------------------
2. Concept ```a``` is created and activated by ```a```, as no concept SDR matches ```a```.
3. ```a``` enters event FIFO of concept ```a```.
4. Event ```a``` is sent to the (other) ```n``` highest priority concepts for temporal inference, there are none.

5. Event ```b.``` comes into the system:
----------------------------------
6. Concept ```b``` is created and activated by ```b```, as no concept SDR matches ```b```.
7. ```b``` enters event FIFO beliefs of concept ```b```.
8. Event ```b``` is sent to the (other) highest priority concepts for temporal inference, there is ```a```.
9. Temporal induction between ```a``` (all events in the FIFO) and ```b``` happens, >creating< ```<a =/> b>``` with ```Truth:Induction```, and ```SDRSet(Imp,SDRTuple(a,b))```. (see https://github.com/patham9/ANSNA/wiki/SDRSet,-SDRTuple)
10. ```<a =/> b>``` enters pre-conditions beliefs of concept ```b``` (and would revise up in there if there would be others of same content).
11. ```<a =/> b>``` enters post-conditions beliefs of concept ```a``` (it's sent back, and also here revision would apply).
12. Temporal intersection between ```a``` (all events in the FIFO) and ```b``` happens, >deriving< ```(&/,a,b)``` with ```Truth:Intersection``` in ALANN fashion with ```prio=prio(concept a)*truthExp(event b), SDRSet(Imp,SDRTuple(a,b))```

13. Event ```(&/,a,b).``` is processed from the derivations:
-----------------------------------------------------
14. Concept ```(&/,a,b)``` is created and activated by ```(&/,a,b)```, as no concept SDR matches ```(&/,a,b)```.
15. ```(&/,a,b)``` enters event FIFO of concept ```(&/,a,b)```.

16. Event a comes into the system:
---------------------------------
17. Concept a activated by ```a```, as the concept SDR matches ```a```.
18. ```a``` enters event FIFO beliefs of concept ```a```.
19. Event ```a``` is sent to the (other) ```n``` highest priority concepts for temporal inference, ```a```, ```b```, and ```(&/,a,b)``` qualify.
20. Temporal induction and temporal intersection as we already saw.
21. Event ```a``` does inference with all the post-conditions beliefs: (if it would be a goal with all pre-conditions)
    ```a.``` and ```<a =/> b>``` derives ```b.``` (in ALANN fashion, with ```prio=prio(concept a)*truthExp(belief <a =/> b>))```

IMPORTANT NOTE:
So far this looked like a minimalistic NARS, without Inheritance, and with custom control strategy,
where each event(task) knows what concept to activate, .
But it's actually one-to-many: There might be multiple "concepts" that match a tasks SDR!

Some definitions of above first:

```
def SDRSet(a,b):
    return [a[i]|b[i] for i in range(term_size)]
Perm = Permutations(term_size).random_element()
```

We assumed terms are encoded by random encoders, encoding an input term to a specific random SDR,
or if the input is a number, encoding close values to close SDR's 
(see HTM encoders: https://numenta.com/assets/pdf/biological-and-machine-intelligence/BaMI-Encoders.pdf)

Now when we use what we have, we already get a lot for free:
An event ```SDRSet(flying,animal,approaching)``` will automatically be seen as a special case of
```SDRSet(animal,approaching)```, because the corresponding concept will match the SDR and thus predict similar consequences!
Note that derivations, that came from matching tasks to concepts has to come with a truth "penalty" for the task's truth value, corresponding to how well ```SDRSet(flying,animal,approaching)``` can stand for ```SDRSet(animal,approaching)```, as the former was used as the latter. See https://github.com/patham9/ANSNA/wiki/SDRInheritance-for-matching,-and-its-truth-value

Inputting implications is also possible:
```SDRSet(Imp,SDRSet(switch,Perm(on)),Perm(SDRSet(light,Perm(on)))). %1.0;0.9%```
which roughly is the same as the structure:
```{Imp,{switch,(*,on)},(*,{light,(*,on)})}```
which will be interpreted as the NAL statement:
```<<switch --> [on]> =/> <light --> [on]>>.```
by ANSNA.

Parametrization matters though:
Clearly only the best matches should receive a task with a given SDR, as it would be too expensive to not consider the SDR/term structure.
On the other hand: Even if a SDR was matched, we still want the new one to be conceptualized (as a low priority concept), probably not if the match was almost perfect though.
