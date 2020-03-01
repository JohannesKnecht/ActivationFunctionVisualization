# ActivationFunctionVisualization


Showing the limits of linear Models, since they come down to linear transformations, they are not able to learn the XOR-Function. The following is a visualization.

# Linear Model (with bias):
<video src="./linear.mp4" width="320" height="240" controls></video>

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
<video src="./relu.mp4" width="320" height="240" controls></video>

    model = tf.keras.Sequential()
    model.add(layers.Dense(2, activation='relu'))
    model.add(layers.Dense(1, activation='linear'))
    
    learning_rate=0.001
    model.compile(loss=tf.keras.losses.MeanSquaredError(),
    optimizer=tf.keras.optimizers.Adam(learning_rate=learning_rate),
    metrics=['accuracy'])

# Sigmoid:
<video src="./sigmoid.mp4" width="320" height="240" controls></video>

    model = tf.keras.Sequential()
    model.add(layers.Dense(2, activation='sigmoid'))
    model.add(layers.Dense(1, activation='linear'))
    
    learning_rate=0.001
    model.compile(loss=tf.keras.losses.MeanSquaredError(),
    optimizer=tf.keras.optimizers.Adam(learning_rate=learning_rate),
    metrics=['accuracy'])

# With more neurons:

Relu:
<video src="./relu_more_neurons.mp4" width="320" height="240" controls></video>

Sigmoid:
<video src="./sigmoid_more_neurons.mp4" width="320" height="240" controls></video>