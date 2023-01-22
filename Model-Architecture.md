## Description of the neural network architecture
***
In this project I choose to go with a deep neural network since its capabilities on recognising complex patters.
There are some key features about this model:
There are 5 layers, 1 input, 3 hidden, and one for the output. All of them are completely customizable by the parameters at the top of the _Dnn_train.py_ file

![image](https://user-images.githubusercontent.com/121761685/213915888-1c7730e7-b45d-4d2d-8bf0-360f0235efcd.png)

Briefly description:
* **num_epochs** is the number of epochs the dnn should train for
* **batch_size** is the number of elements(rows) of the dataset to be passed simultaneously. The higher this number is, the lower the accuracy and time of execution of the model
* **l1_reg** is the level of L1 regularization(more on that later on)
* **l2_reg** is the level of L2 regularization(more on that later on)
* **num_neuron#** are the variable for the number of each layer, 1 is the first, 5 is the last

## Regularization and Dropout
***
Since there are many labels and levels, to prevent overfitting I have implemented some preventions. The fisrt one is L1 regularization, which adds an L1 penalty that is equal to the absolute value of the magnitude of coefficient, or simply restricting the size of coefficients. This help the model understand which labels are more important.
The second method I use is dropout which is a percentuage parameter, related to the 
 used, including the number of layers, the types of layers, and the activation functions used.