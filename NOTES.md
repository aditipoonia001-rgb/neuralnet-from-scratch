# Notes

## Day 1 – What is a neural network?

### The big idea
- A neural network is a function that maps inputs to outputs, e.g. 784 pixel values → "this is a 7".
- It is not programmed with rules. It **learns** by adjusting numbers (weights) using lots of labelled examples.

### Neuron
- A neuron takes several inputs, multiplies each by a **weight**, adds them up, adds a **bias**, then applies an **activation function**.
- Formula: `output = activation(w1*x1 + w2*x2 + ... + wn*xn + b)`
- Weight = how important each input is (can be positive or negative).
- Bias = a shift that controls how easily the neuron "fires", whatever the inputs are.

### Activation functions
- Without them, stacking layers would still just be one big linear function (no better than a single layer).
- **ReLU**: `max(0, x)` — negatives become 0. Simple, fast, used most today.
- **Sigmoid**: `1 / (1 + e^-x)` — squashes any number into (0, 1). Older, used in 3Blue1Brown's videos.

### Layers
- **Input layer**: the raw data (784 pixels for a 28×28 MNIST image, each 0–1).
- **Hidden layers**: neurons in between that learn useful patterns (edges → strokes → shapes).
- **Output layer**: one neuron per class (10 for digits 0–9). The biggest output is the prediction.
- A whole layer = one matrix multiplication: `output = activation(W·x + b)`.

### Forward pass
- Feeding an input through the layers, left to right, to get a prediction.

### Loss (cost)
- One number measuring how wrong the network is.
- Example (squared error): for each output, `(predicted - correct)^2`, summed up.
- Correct answer → small loss. Wrong and confident → big loss.
- Average the loss over many training examples to see how the network does overall.

### Learning = minimising the loss
- The network has thousands of weights and biases → the loss is a function of all of them.
- **Gradient** = for each weight, which direction (and how strongly) changing it would increase the loss.
- **Gradient descent**: move every weight a small step in the *opposite* direction of its gradient → loss goes down.
  - `w = w - learning_rate * gradient`
- **Learning rate**: step size. Too big → jumps around and never settles. Too small → learns very slowly.
- Repeat over many examples → the network gets better and better.

### Backpropagation (preview, details in chapters 3–4)
- The method for calculating every weight's gradient efficiently.
- Uses the **chain rule**, going backwards from the loss to the first layer.

## Derivatives refresher
- Derivative = how fast the output changes when you nudge the input a tiny bit (the slope).
- `d/dx (x^2) = 2x`
- `d/dx (e^x) = e^x`
- `d/dx (log x) = 1/x`
- `d/dx (c*x) = c` (c is a constant)
- **Chain rule**: if `y = f(g(x))`, then `dy/dx = f'(g(x)) · g'(x)` → "derivative of the outside × derivative of the inside".
- Example: `d/dx (3x+1)^2 = 2(3x+1) · 3 = 6(3x+1)`
- Why it matters: a neural network is many functions nested inside each other, so the chain rule tells us how a weight deep inside affects the final loss.

