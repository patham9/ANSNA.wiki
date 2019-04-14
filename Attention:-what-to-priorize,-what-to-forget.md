Attentional Control in ANSNA is mostly following Tony Lofthouse's Adaptive Logic and Neural Network control model, which he developed for his own NARS implementation, based on his expertise about Spiking Neural Networks, over the last two decades. Unfortunately, although a convincing prototype exists (https://github.com/opennars/ALANN2018), this model was not published in a scientific publication yet, so some of its background is explained additionally to implementation details in this section.

Every NARS, and AGI in general, faces the problem of fulfilling practically infinite resource-demands with a finite amount of resources (https://www.semanticscholar.org/paper/Insufficient-Knowledge-and-Resources-A-Biological-Wang/aa7c5b8b49eb132643242987cb5f4c45ededb2be) which are ultimately limited by the processor speed and the RAM available on the machine it runs on. An Attention model can solve this problem as it allows to selectively perform inferences based on contextual cues, which primary importance the ALANN model stresses. It does so by building an analogy to the brain, which is known to be able to save energy by keeping only a tiny proportion of neurons active at the same time (https://www.sciencedirect.com/science/article/pii/S0896627312007568). In biological neural networks, spike cascades appear, where spikes are sent from one neuron to the next, and, potentially even further, if the action potential threshold of the source neuron is overcome, while avoiding re-activations through cyclic connections by enforcing a certain refractory/latency period. The priority value of the spike sent to the target neuron depends on the synapse strength and the action potential, the latter we will call concept priority. In ALANN, the synapse strength is assumed to correspond to the strength of a certain experienced pattern, which is summarized by a NAL truth value corresponding to a belief that is related to the concept the neuron represents. Using NAL as a foundation, this is natural, as concept node **Lighting** can have related beliefs like **Lighting => Thunder**, in that sense, the belief acts like a link connecting concept **Lighting** to **Thunder**, making the **Lighting** concept emit **Thunder** events that are received by the latter, and whenever that happens, also the concept priority of **Thunder** will be increased naturally due to the spike derivation, based on the priority value of the spike, and will decrease quickly. 
From now on, we will refer to spikes as events, neurons as concepts, synapse strength as belief truth.

In ANSNA, action potential thresholds are never fixed, instead it is realized by enforcing a fixed number of active events to be selected from a global priority queue that is ranked by the event priorities, and where the topmost **k** items are selected.

Using this model, ANSNA consists of the following relative forgetting functions, being


**Attention_forgetEven**t: Forget an event using exponential decay. To make lazy update possible, the decay is stronger the longer it wasn't selected anymore. Also this one needs to be radical, there is only a very small window in time in which it is likely for the target concept to generate further derivations, to make sure derivations are still contextually relevant.

**Attention_forgetConcept**: Forget a concept with exponential decay, again, the more the longer it wasn't selected anymore, additionally a lower ''priority threshold" is established, that is dependent on the concept's usefulness. This threshold hampers useful concepts to be forgotten. Usefulness is calculated in the following way:
```
age = currentTime - lastUsed
usefulnessToNormalize = useCount / age
usefulness = usefulnessToNormalize / (usefulnessToNormalize + 1.0);
```

Additionally the neural-network-motivated activation spreading functions applied to event derivations are:

**Attention_activateConcept**: Activates a concept because an event was matched to it, proportional to the priority of the event. The idea here is that the concept sums up the appearing event priorities while leaking priority over time, this way the active concepts tend to be currently contextually relevant ones.

**Attention_deriveEvent**: The derived event gets higher priority if the for the derivation used concept had a high priority (the derivation was contextually relevant), and also gets higher priority if the truth expectation of the for the derivation used belief (a belief event of belief\_event FIFO, or an Implication from a pre- or post-condition table) was high (the synapse had high strength).

**Attention_inputEvent**: Priority positively correlated with the truth expectation of the input event.