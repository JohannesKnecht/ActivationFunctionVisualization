# ActivationFunctionVisualization


Showing the limits of linear Models, since they come down to linear transformations, they are not able to learn the XOR-Function. The following is a visualization.
Click the thumbnail and download the video to get a nice visualization of the learning process.

#### Note: While pushed to GitHub in 2026, the videos were created in 2020 using tensorflow 2.1.0, therefore the code is quite outdated.

# Linear Model (with bias):
[![Video](https://github.com/JohannesKnecht/ActivationFunctionVisualization/blob/main/linear.png)](https://github.com/JohannesKnecht/ActivationFunctionVisualization/blob/main/linear.mp4)


    model = tf.keras.Sequential()
    model.add(layers.Dense(100, activation='linear'))
    model.add(layers.Dense(100, activation='linear'))
    model.add(layers.Dense(1, activation='linear'))
    
    learning_rate=0.001
    model.compile(loss=tf.keras.losses.MeanSquaredError(),
    optimizer=tf.keras.optimizers.Adam(learning_rate=learning_rate),
    metrics=['accuracy'])


# Non-linear Model:

# Relu :
[![Video](https://github.com/JohannesKnecht/ActivationFunctionVisualization/blob/main/relu.png)](https://github.com/JohannesKnecht/ActivationFunctionVisualization/blob/main/relu.mp4)

    model = tf.keras.Sequential()
    model.add(layers.Dense(2, activation='relu'))
    model.add(layers.Dense(1, activation='linear'))
    
    learning_rate=0.001
    model.compile(loss=tf.keras.losses.MeanSquaredError(),
    optimizer=tf.keras.optimizers.Adam(learning_rate=learning_rate),
    metrics=['accuracy'])

# Sigmoid:
[![Video](https://github.com/JohannesKnecht/ActivationFunctionVisualization/blob/main/sigmoid.png)](https://github.com/JohannesKnecht/ActivationFunctionVisualization/blob/main/sigmoid.mp4)

    model = tf.keras.Sequential()
    model.add(layers.Dense(2, activation='sigmoid'))
    model.add(layers.Dense(1, activation='linear'))
    
    learning_rate=0.001
    model.compile(loss=tf.keras.losses.MeanSquaredError(),
    optimizer=tf.keras.optimizers.Adam(learning_rate=learning_rate),
    metrics=['accuracy'])

# With more neurons:

Relu:
[![Video](https://github.com/JohannesKnecht/ActivationFunctionVisualization/blob/main/relu_more_neurons.png)](https://github.com/JohannesKnecht/ActivationFunctionVisualization/blob/main/relu_more_neurons.mp4)


Sigmoid:
[![Video](https://github.com/JohannesKnecht/ActivationFunctionVisualization/blob/main/sigmoid_more_neurons.png)](https://github.com/JohannesKnecht/ActivationFunctionVisualization/blob/main/sigmoid_more_neurons.mp4)
