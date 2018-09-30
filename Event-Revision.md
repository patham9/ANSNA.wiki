To resolve goal conflicts in respect to the current moment, in the goal event FIFOs revision with the first FIFO element has to happen, the result of that revision will then be pushed as the first element of the FIFO.

This allows to resolve goal conflicts like in the following OpenNARS example:
```
//some eternal knowledge of how to achieve the goal
<(&/,pick({SELF},1)) =/> <g --> G>>.
//suddenly some other reason (derived or input) why the action should not the taken
(&/,pick({SELF},1))! :|: %0.0%
//wanting to achieve the goal
<g --> G>! :|:
```
No execution is allowed to happen.

A detail: Only revise with the first FIFO element if the evidental base does not overlap, and additionally, if the occurrence time distance is small enough (say 100ms). This makes sure that the evidental bases don't fill up because of revising with events that don't contribute much because they occur at a distant time. So revision does not consider the events that are not about the same moment. For operation goal events, the truth value will be additionally projected to the current time, as to then decide whether to execute or not dependent on whether the truth expectation of the result will be above DECISION_THRESHOLD.

To be consistent, the revision can also happen in the event FIFO, this make sure that two conflicting sensory signals
```
a. %0.3%
a. %0.7%
```
that happen concurrently, will be merged.