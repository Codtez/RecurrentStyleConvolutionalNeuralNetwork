CIFAR-10 CNN Image Classification Project

This project uses a Convolutional Neural Network (CNN) built with TensorFlow/Keras to classify images from the CIFAR-10 dataset into 10 categories.

Dataset:

50,000 training images
10,000 test images
32x32 RGB images
Classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck

Model:
The CNN includes convolutional layers, max pooling, batch normalization, dropout, and a softmax output layer for classification.

Training:

Optimizer: Adam
Loss: Sparse Categorical Crossentropy
Key improvement: data augmentation (flips, shifts, brightness changes)

Results:

Started around ~64% accuracy
Improved to ~75% with architecture changes
Final model reached ~90% accuracy on the CIFAR-10 validation set

Testing:
The model was tested on real-world images (outside CIFAR-10), including:

A photo of a cat
A photo of a drawn bird

Results:

Bird was correctly classified
Cat was classified as a frog 🐸

This highlights a common issue in CNNs: models can struggle with real-world images due to differences from training data.

Tools Used:

Python
TensorFlow / Keras
Pandas
Numpy
Jupyter Notebook

Key Takeaway:
Data augmentation had the biggest impact on improving accuracy, and even strong CNNs can misinterpret real-world images.

Fun note:
Apparently, my sister’s cat is a frog.
