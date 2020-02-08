# A 2-process stochastic model of sensorimotor adaptation

***

This wiki introduces a novel 2-process model of sensorimotor adaptation. While this model was first motivated by results from visual error clamp adaptation studies [citation], it describes a framework that can be applied to sensorimotor adaptation as a more general phenomenon. This structure for motor learning may indeed have relevance in more generic tool-learning, such as the increasingly popular field of brain-machine interfaces. 


In short, the model contains 2 serial stochastic processes, referred to as **Signal Detection** and **Signal Attention**: 

1. Following a motor command, discrepancies between expected and actual sensory feedback are first detected in binary fashion. Posed as a signal detection problem, these error signals occur with a probability that depends on the magnitude of error, i.e. the larger the discrepancy, the more likely an error will be detected. 

2. In the second half of the model, a determination is made whether the plant (mapping between sensory and motor space) should be updated as a result of the error detection. Such a determination is made based on the history of control over the plant. If many recent updates have been made to the plant without having any associated changes in sensory feedback, the probability of updating the plant will decrease. In lay terms: if your attempted change has no consequences, then you should stop making an effort.
