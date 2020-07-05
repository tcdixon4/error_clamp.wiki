# A 2-process stochastic model of sensorimotor adaptation

***

This wiki introduces a novel 2-process model of sensorimotor adaptation. While first motivated by results from visual error clamp adaptation studies [citation], it describes a framework that can be applied to sensorimotor adaptation as a more general phenomenon. The ideas behind the model are intended to be quite flexible - applicable for learning any form of controllable effector with any form of correlated sensory feedback. This may include learning dynamics of tools or abstract effectors such as brain-machine interfaces. 




In short, the model contains 2 serial stochastic processes, referred to as **Signal Detection** and **Signal Attention**: 


**1.** Following a motor command, discrepancies between expected and actual sensory feedback are first detected in binary fashion. Posed as a signal detection problem, these error signals occur with a probability that depends on the magnitude of error, i.e. the larger the discrepancy, the more likely an error will be detected. 

**2.** If an error has been detected, a determination is then made whether the internal model of the plant (mapping between sensory and motor space) should be updated as a result. Such a determination is made based on the history of control over the plant. If many recent updates have been made to the internal model without any associated changes in sensory feedback, the probability of updating the plant will decrease, i.e. if your attempted changes have no consequences, then you will stop making an effort.
