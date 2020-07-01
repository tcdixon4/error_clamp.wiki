The first stage of the model is posed as a signal detection problem. The high-level ideas and the mathematical implementation are outlined below in the context of visuomotor adaptation.

When presented with a visual reach target, individuals issue a motor command intended to control their arm from a starting position to the target. For a given motor command there will be some associated output that can be perceived visually. We will refer to this transformation as the "transfer function", and the object that it describes as the "plant". The decision of which motor command to deliver based on the visual information provided reflects an internal model of this plant, which has been groomed by past experience. Each motor command is therefore accompanied by an _expected_ sensory outcome, reflecting a simulation of the motor command through the internal model of the plant, and an _actual_ sensory outcome. Adaptation describes the process by which the internal model of the plant is updated to more accurately represent the true transfer function between motor and visual space.

This first stage of the model is concerned with the type of error corrective signal used in adaptation. During adaptation, there must be some form of comparison between the _expected_ and _actual_ sensory outcomes that results in an error signal. The most common model of visuomotor adaptation utilizes a form of gradient descent with a continuous graded error signal. This takes the form of a standard linear dynamical system:

&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; <img src="https://render.githubusercontent.com/render/math?math=x_{n%2B1} = Ax_n %2B Bu_n"> <br />   

Here, `x` represents the state of the internal model of the plant. `A` is a forgetting/remembering term that indicates how much of the previous state to retain. `u` is a continuous valued error signal computed as the difference between target and observed endpoint position. Lastly, `B` is a learning rate that controls the proportion of observed error that you correct for. In machine learning, one would call this the "step size" for gradient descent.


IN PROGRESS


