The Sample Scripts folder holds many example of writing scripts for Neuroptikon.


## How To Add An Image to a Neuron
The example script "Sample Scripts/Neuron Image Example.py" shows a basic example of a neuron with an image attached.
 
To attach an image create a neuron with a list of dictionaries with the image's title and path to the image for the neuronImage parameter. Make sure that Neuroptikon can access the image path.

    neuron1 = network.createNeuron(name = '1', neuronImage=[{'label': "Neuron 1's image", 'path':'./neuron1.jpg'}])

To view the image, inspect the neuron by selecting it and from the menu click "View>Open Inspector Window". You can see a thumbnail of the image in the Neuron tab and a larger image in the Neuron Image tab.