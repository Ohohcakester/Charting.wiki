Weight Optimisation
=============
The idea behind this is that a data dictionary has multiple parameters (e.g. 'Open', 'High', 'Low', 'Close'), in addition to other self-defined parameters in *parameters.py* like 'avgClose'.

Instead of using just information from 'Close' to compute similarity scores between intervals to predict the value of 'Close', could we instead use some combination of the different parameters to compute similarity scores to predict 'Close' instead?

To do this, we compute a linear weighted sum of the various parameters, and attempt to use that to compute similarity scores. We use **Weight Optimisation** to find the optimal choice of weights to maximise the accuracy of the prediction.

i.e.
* We are given an objective function `f: dataList -> utility score`.
* And we are given multiple dataLists `D1, D2, ... Dn`. (in mathematical terms, each `Di` can be seen as a vector)
* We want to find the values of `w1, w2, ... wn` that maximises `f(w1D1 + w2D2 + ... + wnDn)`.

Particle Swarm Optimisation from the `pyswarm` module is used for the weight optimisation process.

The parameters to optimise are configured in the variable *parametersToOptimise*.
The algorithms to use in the optimisation are chosen in the variable *algosToTest*. The average score of the algorithms is used as the utility value to be maximised.

To run the weight optimisation, call the *optimise()* function in `weightoptimisation.py`.

##### Example Usage
```python
import weightoptimisation

weightoptimisation.optimise()
```


How it Works
=============
The function `testAlgosWeighted` is a function that has been modified from *testalgos.py*. Instead of grouping up and computing a similarity score using a single dataList *'Close'*, it uses a "merged" dataList, which is a dataList that is a **weighted linear combination** of multiple dataLists from *data*.

The linear combination is computed by running a lambda function `weightDataFun(data)`, that takes in the full *data* dictionary, and returns a single dataList which is a linear combination of the different parameters in *data*.

The function `weightDataFun(data)` is generated from the decorator function `weightData(weightDict)`, which takes in a **Weight Dictionary** that specifies the weight of each paramter, and returns a function *weightDataFun* that computes the corresponding linear combination dataList as mentioned above.

#### Weight Dictionary
A **Weight Dictionary** is a dictionary (parameterName => weight).
This is an example of a weight dictionary:
```python
{
    'Close': 0.5
    'RatioClose': 0.1
    'AvgClose': 0.2
    'DiffCloseSign': 0.1
    'RunningRatio': 0.1
}
```
This means that the parameter **'Close'** has a weight of **0.5**, **'AvgClose'** has a weight of **0.2**, and the other parameters each have a weight of **0.1**.

The weight dictionary is generated from a weight array in the inner function `testWithWeights(weights)` in the `optimise()` function.
The values of the weight array to be used come from the particle swarm optimisation algorithm.
