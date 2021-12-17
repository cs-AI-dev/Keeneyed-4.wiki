# Keeneyed-4 Neural Networking
When you execute a project's `master.py` file, you don't need to import any of the packages included in the drivers, those are build-in for you.  
The Keeneyed-4 system allows for powerful neural networking systems to be set in place, and allows users to construct Markov bots, feedforward perceptrons, and recurrent neural networks without having to limit the neuron's functionality to a single line of math.  

First, we need to understand what artificial neural networks even are before we start to use them. **Artificial neural networks**, sometimes abbreviated to **neural nets** or simply **ANN**s, are series of neurons, each of which store self-modifying algorithms (usually lines of calculus or simple programs) that feed their outputs into other neurons. There are several types of neural networks which the Keeneyed-4 system supports, but the simplest is a **feedforward neural network** (or an **FNN**).  

## FNNs
FNNs are sets of neurons organized into an input layer, where information is first fed into the system, an output layer, where information is retrieved from the FNN, and in-between "hidden" layers, where operations are performed. The hidden layers are numbered, the input layer is 0, and the output layer is numbered at however many hidden layers there are plus two (one for the input layer and one for itself). In an FNN, information is passed into the neurons in the input layer, which process the information. Then, for all subsequent layers, each neuron in the layer receives all the outputs from all the neurons in the layer before it and output each of their processed information to each of the neurons in the proceeding layer. This way, information can be processed step-by-step using the FNN.

Here's an example FNN structure with 2 layers -   
    
    Input      Hidden 1   Hidden 2   Output
    
             ┌ neuron 2 ┬ neuron 5 ┐
    neuron 1 ┼ neuron 3 ┼ neuron 6 ┼ neuron 8
             └ neuron 4 ┴ neuron 7 ┘

This FNN consists of 4 layers and 8 neurons. This is actually a relatively simple FNN. FNNs can reach dozens of layers and hundreds of neurons; after an FNN reaches a total of 5 layers (regardless of how many total neurons the net has) it is usually called a **deep** neural network. Deep neural networks (or as they're sometimes referred to as DNNs) are useful in chatbots, natural language processing, prediction algorithms, computer vision, and many other fields.  

### Step By Step
Even though this FNN is largely simple, here's a step-by-step process on how information is fed through it:  

1. Information is fed into **neuron 1**, which processes it.
2. The output of **neuron 1** is fed into **neurons 2, 3,** and **4**, which independently process **neuron 1's output.**
3. The independent outputs of **neurons 2, 3,** and **4** are all fed into **neuron 5**.
4. The independent outputs of **neurons 2, 3,** and **4** are all fed into **neuron 6**.
5. The independent outputs of **neurons 2, 3,** and **4** are all fed into **neuron 7**.
6. **Neurons 5, 6,** and **7** process the information provided to them and give that information to **neuron 8**.
7. **Neuron 8** process the information given to it and passes its output to the user.

We can extend this process in any direction, adding more layers to the neural net or adding more neurons to the individual layers. For example, layer 3 (hidden layer 2) might not have three neurons, but three hundred, each receiving the information outputted by layer 2 (hidden layer 1). Or, there might not be two hidden layers in the net, but twenty, each receiving and processing the information sent by the previous layer and passing outputs to the next.  

### In KE4
Now, let's see how we can construct this exact neural network in Python using the Keeneyed-4 artificial intelligence system.

    # Example FNN master callback
    
    ...
    
    myfnn = FeedforwardNeuralNetwork([
        neuron.input(
            name = "neuron_1",
            evolvingArgumentsDictionary = {},
            function = inputFunction,
            layer = 0
        ),
        neuron.hidden(
            name = "neuron_2"
            evolvingArgumentsDictionary = {},
            function = hiddenFunction.
            layer = 1,
        ),
        ...
        neuron.output(
            name = "neuron_8",
            evolvingArgumentsDictionary = {},
            function = inputFunction,
            layer = 3
        ),
    ])

## Construction
This code creates an object, `myfnn`, which allows us to run data through the defined neural network. The only argument given to the `FeedforwardNeuralNetwork` object's initialization is `neuronList`, to say, a list of neurons with their names, self-modifying variables, functions, and layers predefined. Each neuron takes 4 arguments:  

### The `name` Argument
`name`, which defines the name of the neuron. The name allows you to get data from the previous layer inside a neuron function. Each function given to neurons must contain an argument `standardArguments`, into which data from previous layers are given to the function. The function can access these data like a dictionary, using the names of the neurons that outputted individual data as the key to access said data. For example, if we have an FNN with two hidden layers, the first with neurons named `n1`, `n2`, and `n3`, we can access these data in a neuron in the second hidden layer like so -  
  
    ...  
    print("Neuron in layer 2 receiving info " + str(standardArguments["n1"] + " from n1."))  
    print("Neuron in layer 2 receiving info " + str(standardArguments["n2"] + " from n2."))  
    print("Neuron in layer 2 receiving info " + str(standardArguments["n3"] + " from n3."))  
    return standardArguments["n1"] + standardArguments["n2"] + standardArguments["n3"]

### The `evolvingArguments` Argument
`evolvingArguments`, which define arguments that are given to the function each time that the function is run and which are changed by the running of the function, depending on its output. For example, a snippet from the Keeneyed-4 Namesake AGI preformat -   

    if o < evolvingArguments["emphasis_threshold_h2"]:
	if o < evolvingArguments["emphasis_threshold_h1"]:
            if o < evolvingArguments["emphasis_threshold_l0"]:
		if o < evolvingArguments["emphasis_threshold_l1"]:
		    if o < evolvingArguments["emphasis_threshold_l2"]:
			parent.evolvingArguments["emphasis_threshold_l2"] += 1
			    return "l3"
		    else:
			parent.evolvingArguments["emphasis_threshold_l2"] -= 1
	                parent.evolvingArguments["emphasis_threshold_l1"] += 1
			return "l2"
		else:
	            parent.evolvingArguments["emphasis_threshold_l1"] -= 1
	            parent.evolvingArguments["emphasis_threshold_l0"] += 1
		    return "l1"
	    else:
		parent.evolvingArguments["emphasis_threshold_l0"] -= 1
		parent.evolvingArguments["emphasis_threshold_h1"] += 1
		return "l0"
	else:
	    parent.evolvingArguments["emphasis_threshold_h1"] -= 1
	    parent.evolvingArguments["emphasis_threshold_h2"] += 1
	    return "h1"
    else:
	parent.evolvingArguments["emphasis_threshold_h1"] -= 1
	return "h2"

In this code, depending on the value of `o` (whose actual meaning is unimportant), the system places the value into a set of thresholds, but before returning the value and quitting the function, it uses `parent.evolvingArguments["emphasis_threshold_xx"]. -/+= 1` to "widen". the thresholds that the value of `o` must fall into to return the same value again. Essentially, this function automatically trains `o` to be categorized based on the prevalence of the categories, which the neuron can recognize by repeatedly running the function. In addition, the function can adapt over time: if the average input values of `o` are increased or decreased, the function will adjust to match.  
> In this case, the `parent.` section of the automatic adaption system refers to the neuron which has this function as its own, such that variables inside the neuron can be changed from the function.  