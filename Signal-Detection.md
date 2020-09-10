The first stage of the model is posed as a signal detection problem and is concerned with the type of error corrective signal used in adaptation. The high-level ideas and mathematical implementation are outlined below in the context of visuomotor adaptation.

## Fundamentals of adaptation using sensory prediction errors (SPE)

When presented with a visual reach target, individuals issue a motor command intended to control their arm from a starting position to the target. For a given motor command there will be some associated output that can be perceived visually. We will refer to this transformation as the "transfer function", and the object that it describes as the "plant". The decision of which motor command to deliver based on the visual information provided reflects an internal model of this plant, which has been groomed by past experience. Each motor command is therefore accompanied by an _expected_ sensory outcome, reflecting a simulation of the motor command through the internal model of the plant, and an _actual_ sensory outcome. Adaptation describes the process by which the internal model of the plant is updated to more accurately represent the true transfer function between motor and visual space.

## Error corrective signals

### Continuous graded error signals and gradient descent

During adaptation, there must be some form of comparison between the _expected_ and _actual_ sensory outcomes that results in an error corrective signal. The error signal can theoretically take multiple forms. The most common model of SPE adaptation uses continuous graded error signals with gradient descent. This is formalized as a standard linear dynamical system:

&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; <img src="https://render.githubusercontent.com/render/math?math=x_{n%2B1} = Ax_n %2B Bu_n"> <br />   

Here, `x` represents the state of the internal model of the plant. `A` is a forgetting/remembering term that indicates how much of the previous state to retain. `u` is a continuous valued error signal computed as the difference between target and observed endpoint position or trajectory angle. Lastly, `B` is a learning rate that controls the proportion of observed error that will be corrected for. In machine learning, one would call this the "step size" for gradient descent.

### Binary error signals and stochastic detection

Binary errors are another form of corrective signal that can drive adaptation. One example of this is learning from reward prediction errors (RPE), which simply indicate success or failure. This has been shown to drive adaptation in the absence of visual feedback in a visuomotor rotation task (Izawa and Shadmehr, 2011). Here we propose a form of SPE adaptation that is driven by binary discrimination of errors. Importantly, error detection is stochastic as well, with probability of detection being a function of the error size:

&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; <img src="https://render.githubusercontent.com/render/math?math=k\in \{ 0,1\} ">  
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; <img src="https://render.githubusercontent.com/render/math?math=p(k=1 \mid d) = f(d)"> <br />

$ \pi $ Where `k` is a Bernoulli random variable that describes whether an error was detected, and `d` is the error magnitude on which the probability depends. In practice, the conditional probability function need only be bounded on the range <img src="https://render.githubusercontent.com/render/math?math=[0,1]">, with <img src="https://render.githubusercontent.com/render/math?math=f(0)=0">. While the function should be non-decreasing over a reasonable range, one may choose to implement a decreasing regime to ignore large errors, which is an empirical result of adaptation studies. In our code example, we have used the cumulative density function of the normal distribution as our conditional probability function, parameterized by `μ` and `σ` and evaluated at `d`. 

[[images/error_detection_probability.png]]

The stochasticity of error detection is a key feature that guarantees convergence. If we think of each experience/iteration of behavior as a step in a Markov process, then our probability of detecting an error (and subsequently changing behavior) reduces as one approaches optimal behavior. Considerations about "directionality" of error signals are discussed in the section [Weaknesses of the model and other considerations](https://github.com/tcdixon4/error_clamp/wiki/Weaknesses-of-the-model-and-other-considerations).






