## Description

The task focuses on building and comparing convolutional neural networks for Fashion-MNIST image classification.

The work is divided into two parts:

**Part 1** - Training several CNN architectures from scratch, tuning hyperparameters, and comparing their performance to a previously built MLP.

**Part 2** - Using VGG16 as a convolutional feature extractor and performing fine-tuning to improve classification accuracy.

All experiments include model evaluation, training curves, and classification reports.

## Technologies 

- **Python**
- **TensorFlow / Keras**
- **NumPy**
- **Matplotlib**
- **Scikit-learn**
- **Pretrained VGG16**
- **Jupyter Notebook**

## Functionality

### Part 1 CNN 

**Implemented:**
- Custom CNN builder with configurable parameters:
   - Number of filters
   - Dropout
   - Learning rate
   - Batch size
- Three experimental configurations:
   - CNN_baseline
   - CNN_deeper
   - CNN_regularized
- Early stopping and validation monitoring
- Training curve visualization
- Model comparison by best validation accuracy
- Final evaluation on test dataset
- Classification report for all Fashion-MNIST classes

**Best model:**
*CNN_regularized - 0.926 validation accuracy, 0.9198 test accuracy*

### Part 2 VGG16

Implemented:
- VGG16 as a convolutional backbone
- Image resizing from 28x28x1 to 224x224x3
- Two-stage training:
   - Feature extraction (VGG frozen)
   - Fine-tuning last convolutional blocks 
- Training curves and metrics
- Full classification report

**Best result:**
*VGG16 fine-tuned - 0.931 validation accuracy, 0.929 test accuracy*

## Links

- GitHub Repository

https://github.com/OAtamanchuk/goit-ds-hw-13
