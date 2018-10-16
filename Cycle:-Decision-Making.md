# Operations

Operations are a **(SDR, Action)** tuple, Action is a procedure without arguments, expected to finish in constant time.
They are registered using **ANSNA_RegisterOperation(SDR sdr, Action procedure)** method.

# Decision Making Rule

1. When a goal event gets taken out from the attention buffer, the event gets matched to the closest concept, and, sometimes, triggers a revision in the **goal_event** FIFO.
2. The goal event, or instead the revised one in case that revision happened, now gets matched to the existing operations **(Op_SDR_i, Procedure_i)** where the match succeeds if all 1-bits of the operation are in the event SDR, and then the event gets projected to the current moment, leading to **TruthProjected**. So in OpenNARS terms, the event processed in concept **a** would be interpreted as some kind of **(&/,a,op())!**, in this case the event is also not allowed to trigger the creation of a own concept. Now we go through the **belief_event** FIFO of **a**, take the item **b** with the highest confidence in regard to the current time and closest SDR (using projection and SDR_Inheritance) to the one resulting having the operation SDR substracted from the goal SDR, and calculate **TruthResult=Deduction(TruthProjected, Truth(b))**. If this truth value is above **DECISION_THRESHOLD**, the corresponding action **Procedure_i** gets called.

# Procedure Learning

3. To make the system aware of the execution, for each of the **CONCEPT_SELECTIONS** highest priority-concepts, the first belief_event FIFO element gets "copied", This copy receives a new SDR, being **OR(OldSDR, Op_SDR_i)**, and is then added to the FIFO with **FIFO_Add**, **not** leading to revision, **not** replacing the original, **not** causing a new event going into attention buffer, **but** making the system effectively re-interpret the event as being a pre-condition under which the operation was executed, so that when a next event **c** interacts with the concept for temporal inference, **<(&/,oldSDR,Op_SDR_i) =/> c>.** will naturally be formed with temporal induction. 