Attention is mostly following Tony Lofthouse's ALANN control model.

It includes relative forgetting functions, being


**Attention_forgetEven**t: Forget an event using exponential decay. To make lazy update possible, the decay is stronger the longer it wasn't selected anymore.

**Attention_forgetConcept**: Forget a concept with exponential decay, again, the more the longer it wasn't selected anymore, additionally supporting a lower "priority threshold" that is dependent on its usefulness, that hampers useful concepts to be forgotten. Usefulness is calculated as
```
age = currentTime - lastUsed
usefulnessToNormalize = useCount / age
usefulness = usefulnessToNormalize / (usefulnessToNormalize + 1.0);
```

as well as neural-network-motivated activation spreading functions: 

**Attention_activateConcept**: Activates a concept because an event was matched to it, proportional to the priority of the event. The idea here is that the concept sums up the appearing event priorities while leaking priority over time.

**Attention_deriveEvent**: The derived event gets higher priority if the for the derivation used concept had a high priority (the derivation was contextually relevant), and also gets higher priority if the truth expectation of the for the derivation used belief (an belief event of belief_event FIFO, or an Implication from a pre- or post-condition table) was high (the synapse had high strength). 
Attention_inputEvent: Only dependent on the truth expectation of the event.