### 1. Perform the following Steps:

## **I) Use the source code for CNN and run it on a different data set and report the following:**


## Training and Testing Data
![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP11/Figures/CIFAR_Dataset_Train_Test.png)

## Prediction Data
![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP11/Figures/CIFAR_Dataset_Prediction.png)


### a) Accuracy of the model
Accuracy of the model from the data is 47.02%

### b) Describe the Data set
The CIFAR-10 data set consists of 60000 32x32 colour images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.

The data set is divided into five training batches and one test batch, each with 10000 images. The test batch contains exactly 1000 randomly-selected images from each class. The training batches contain the remaining images in random order, but some training batches may contain more images from one class than another. Between them, the training batches contain exactly 5000 images from each class.



### c) Hyper parameters that you have used 
epochs=15, batch_size=32, verbose=2, validation_split=0.2


### d) Any other observation that you have made
Hyper parameters are epochs=30, batch_size=32, verbose=2, validation_split=0.2
No.of.epochs increase, accuracy of the model increased from 47.02% to 48 96%.
![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP11/Figures/CIFAR_Change_Epochs.png)


### Training Accuracy vs Testing Accuracy
Hyper parameters are epochs=50, batch_size=32, verbose=2, validation_split=0.2
No.of.epochs increases from 30 to 50, Training Accuracy increase from 58 to 66 percent, but it does not that much  affect in testing accuracy.

![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP11/Figures/Accuracy_Train_Test.png)
