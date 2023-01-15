Results and hyperparameters used to achieve said results

# Outline

1. [MNIST](https://github.com/IT-Coimbra/RedBit/wiki/Quantization-Results#mnist)
    * [LeNet-5](https://github.com/IT-Coimbra/RedBit/wiki/Quantization-Results#lenet-5)
2. [CIFAR-10](https://github.com/IT-Coimbra/RedBit/wiki/Quantization-Results#cifar-10)
    * [ResNet-20](https://github.com/IT-Coimbra/RedBit/wiki/Quantization-Results#resnet-20)
    * [ResNet-50](https://github.com/IT-Coimbra/RedBit/wiki/Quantization-Results#resnet-50)
    * [VGG-16](https://github.com/IT-Coimbra/RedBit/wiki/Quantization-Results#vgg-16)
3. [ImageNet](https://github.com/IT-Coimbra/RedBit/wiki/Quantization-Results#imagenet)
    * [AlexNet](https://github.com/IT-Coimbra/RedBit/wiki/Quantization-Results#alexnet)
    * [ResNet-18](https://github.com/IT-Coimbra/RedBit/wiki/Quantization-Results#resnet-18)
    * [VGG-16](https://github.com/IT-Coimbra/RedBit/wiki/Quantization-Results#vgg-16-to-do-finish)

## MNIST

### LeNet-5

Hyperparameters used to train LeNet-5 with the MNIST dataset and respective accuracy results.

The batch size was set to 128, the number of workers in the data loader was set to 4, the learning rate reduces 10x every 20 epochs, and the accuracy result is the best result on the validation set when training the model for 100 epochs.

The XNOR-Net quantization method uses ReLU after convolutional layers.

\* - The quantization method only uses 3 of 4 possible values (ternary value quantization).

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
    <th rowspan="2">Accuracy</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <th>Baseline</th>
    <td>32</td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0.0001)</td>
    <td>0.01</td>
    <td>99.59%</td>
  </tr>
  <tr>
    <th rowspan="9">QNN</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam(wd=0)</td>
    <td>0.001</td>
    <td>99.69%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>0.01</td>
    <td>99.52%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td rowspan="2">0.001</td>
    <td>99.55%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>99.63%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>0.01</td>
    <td>99.56%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td rowspan="2">0.001</td>
    <td>99.45%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>98.88%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td rowspan="2">0.01</td>
    <td>99.22%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>98.90%</td>
  </tr>
  <tr>
    <th rowspan="9">DoReFa-Net</th>
    <td>32</td>
    <td>32</td>
    <td>Adam(weight_decay=0)</td>
    <td>0.01</td>
    <td>99.67%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>SGD(momentum=0.9, weight_decay=0)</td>
    <td>0.1</td>
    <td>99.69%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td rowspan="4">Adam(weight_decay=0)</td>
    <td rowspan="2">0.001</td>
    <td>99.68%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>99.6%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>0.01</td>
    <td>99.69%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.001</td>
    <td>99.62%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td rowspan="3">SGD(momentum=0.9, weight_decay=0)</td>
    <td rowspan="3">0.1</td>
    <td>99.07%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>99.61%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>99.06%</td>
  </tr>
  <tr>
    <th rowspan="2">XNOR-Net</th>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">Adam(weight_decay=0)</td>
    <td rowspan="2">0.001</td>
    <td>99.63%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>99.37%</td>
  </tr>
  <tr>
    <th rowspan="2">TWN</th>
    <td>32</td>
    <td>32</td>
    <td>Adam(weight_decay=0)</td>
    <td>0.001</td>
    <td>99.63%</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0)</td>
    <td>0.1</td>
    <td>99.63%</td>
  </tr>
  <tr>
    <th>TTQ</th>
    <td>2 * </td>
    <td>32</td>
    <td>Adam(weight_decay=0)</td>
    <td>0.01</td>
    <td>99.47%</td>
  </tr>
</tbody>
</table>

## CIFAR-10

### ResNet-20

Hyperparameters used to train ResNet-20 with the CIFAR-10 dataset and respective accuracy results.

The batch size was set to 128, the number of workers in the data loader was set to 1, the learning rate reduces 10x every 60 epochs, and the accuracy result is the best result on the validation set when training the model for 200 epochs.

The XNOR-Net quantization method uses ReLU after convolutional layers.

\* - The quantization method only uses 3 of 4 possible values (ternary value quantization).

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
    <th rowspan="2">Accuracy</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <th>Baseline</th>
    <td>32</td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0.0001)</td>
    <td>0.1</td>
    <td>91.70%</td>
  </tr>
  <tr>
    <th rowspan="9">QNN</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam(weight_decay=0)</td>
    <td rowspan="3">0.01</td>
    <td>91.06%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>89.40%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td>89.29%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>0.001</td>
    <td>89.19%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">0.01</td>
    <td>89.80%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>83.14%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.001</td>
    <td>69.94%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td rowspan="2">0.01</td>
    <td>82.73%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>58.10%</td>
  </tr>
  <tr>
    <th rowspan="9">DoReFa-Net</th>
    <td>32</td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0)</td>
    <td>0.1</td>
    <td>90.40%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td rowspan="8">Adam(weight_decay=0)</td>
    <td>0.01</td>
    <td>89.42%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td rowspan="3">0.001</td>
    <td>88.27%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>89.56%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>89.42%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.01</td>
    <td>88.24%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.001</td>
    <td>62.17%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>0.01</td>
    <td>87.11%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0.001</td>
    <td>62.70%</td>
  </tr>
  <tr>
    <th rowspan="2">XNOR-Net</th>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">Adam(weight_decay=0)</td>
    <td rowspan="2">0.001</td>
    <td>88.95%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>77.40%</td>
  </tr>
  <tr>
    <th rowspan="2">TWN</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="2">Adam(weight_decay=0)</td>
    <td rowspan="2">0.01</td>
    <td>90.59%</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
    <td>90.60%</td>
  </tr>
  <tr>
    <th>TTQ</th>
    <td>2 * </td>
    <td>32</td>
    <td>Adam(weight_decay=0)</td>
    <td>0.001</td>
    <td>89.11%</td>
  </tr>
</tbody>
</table>

### ResNet-50

Hyperparameters used to train ResNet-50 with the CIFAR-10 dataset and respective accuracy results.

The batch size was set to 128, the number of workers in the data loader was set to 1, the learning rate reduces 10x every 60 epochs, and the accuracy result is the best result on the validation set when training the model for 200 epochs.

The XNOR-Net quantization method uses ReLU after convolutional layers.

\* - The quantization method only uses 3 of 4 possible values (ternary value quantization).

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bitwidth</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
    <th rowspan="2">Accuracy</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <th>Baseline</th>
    <td>32</td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0.0001)</td>
    <td>0.1</td>
    <td>92.97%</td>
  </tr>
  <tr>
    <th rowspan="9">QNN</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="8">Adam(weight_decay=0)</td>
    <td rowspan="6">0.01</td>
    <td>92.67%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>88.83%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td>88.66%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>91.42%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>91.66%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>82.92%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.001</td>
    <td>72.99%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>0.01</td>
    <td>81.93%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <th rowspan="9">DoReFa-Net</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam(weight_decay=0)</td>
    <td>0.001</td>
    <td>91.64%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td rowspan="3">0.01</td>
    <td>89.46%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td>89.73%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>91.26%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>0.001</td>
    <td>91.37%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.01</td>
    <td>89.11%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.001</td>
    <td>68.61%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>0.01</td>
    <td>88.78%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0.001</td>
    <td>63.46%</td>
  </tr>
  <tr>
    <th rowspan="2">XNOR-Net</th>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">Adam(weight_decay=0)</td>
    <td rowspan="2">0.001</td>
    <td>90.44%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>81.90%</td>
  </tr>
  <tr>
    <th rowspan="2">TWN</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="2">Adam(weight_decay=0)</td>
    <td rowspan="2">0.01</td>
    <td>92.45%</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
    <td>91.89%</td>
  </tr>
  <tr>
    <th>TTQ</th>
    <td>2 * </td>
    <td>32</td>
    <td>Adam(weight_decay=0)</td>
    <td>0.001</td>
    <td>90.91%</td>
  </tr>
</tbody>
</table>

### VGG-16

Hyperparameters used to train VGG-16 with the CIFAR-10 dataset and respective accuracy results.

The batch size was set to 128, the number of workers in the data loader was set to 1, the learning rate reduces 10x every 60 epochs, and the accuracy result is the best result on the validation set when training the model for 200 epochs.

The XNOR-Net quantization method uses ReLU after convolutional layers.

\* - The quantization method only uses 3 of 4 possible values (ternary value quantization).

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bitwidth</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
    <th rowspan="2">Accuracy</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <th>Baseline</th>
    <td>32</td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0.0001)</td>
    <td>0.01</td>
    <td>93.37%</td>
  </tr>
  <tr>
    <th rowspan="9">QNN</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="4">SGD(momentum=0.9, weight_decay=0)</td>
    <td rowspan="4">0.01</td>
    <td>92.97%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>88.40%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td>88.13%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>91.99%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td rowspan="2">SGD(momentum=0.9, weight_decay=0)</td>
    <td>0.001</td>
    <td>86.45%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.01</td>
    <td>35.99%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <th rowspan="9">DoReFa-Net</th>
    <td>32</td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0)</td>
    <td>0.01</td>
    <td>92.83%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td rowspan="3">Adam(weight_decay=0)</td>
    <td rowspan="2">0.00001</td>
    <td>70.39%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td>69.43%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>0.0001</td>
    <td>90.84%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0)</td>
    <td>0.01</td>
    <td>92.67%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>Adam(weight_decay=0)</td>
    <td>0.00001</td>
    <td>68.24%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td rowspan="2">SGD(momentum=0.9, weight_decay=0)</td>
    <td>0.1</td>
    <td>90.12%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0.01</td>
    <td>73.96%</td>
  </tr>
  <tr>
    <th rowspan="2">XNOR-Net</th>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">Adam(weight_decay=0)</td>
    <td rowspan="2">0.001</td>
    <td>92.23%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>77.98%</td>
  </tr>
  <tr>
    <th rowspan="2">TWN</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="2">SGD(momentum=0.9, weight_decay=0)</td>
    <td rowspan="2">0.01</td>
    <td>92.93%</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
    <td>92.30%</td>
  </tr>
  <tr>
    <th>TTQ</th>
    <td>2 * </td>
    <td>32</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
</tbody>
</table>

## ImageNet

### AlexNet

Hyperparameters used to train AlexNet with the ImageNet dataset and respective accuracy results.

The batch size was set to 128, the number of workers in the data loader was set to 8, the learning rate reduces 10x every 30 epochs, and the accuracy result is the best result on the validation set when training the model for 100 epochs.

The XNOR-Net quantization method uses ReLU after convolutional layers.

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
    <th rowspan="2">Accuracy<br>(top-1<br>top-5)</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <th>Baseline</th>
    <td>32</td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0.0001)</td>
    <td>0.01</td>
    <td>61.01%<br>82.95%</td>
  </tr>
  <tr>
    <th rowspan="9">QNN</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam(weight_decay=0)</td>
    <td rowspan="5">0.001</td>
    <td>59.26%<br>81.56%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>55.48%<br>78.39%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td>53.18%<br>76.62%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>46.44%<br>71.19%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>52.57%<br>76.26%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.01</td>
    <td>37.09%<br>61.91%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td rowspan="3">0.001</td>
    <td>29.51%<br>53.53%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>45.63%<br>70.01%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>38.42%<br>62.96%</td>
  </tr>
  <tr>
    <th rowspan="9">DoReFa-Net</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam(weight_decay=0)</td>
    <td rowspan="5">0.0001</td>
    <td>53.39%<br>72.90%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>50.52%<br>70.56%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td>50.35%<br>70.92%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>51.10%<br>71.67%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>50.93%<br>71.47%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.001</td>
    <td>48.95%<br>70.38%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.00001</td>
    <td>30.82%<br>53.80%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>0.0001</td>
    <td>47.96%<br>70.17%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0.00001</td>
    <td>30.40%<br>53.29%</td>
  </tr>
  <tr>
    <th rowspan="2">XNOR-Net</th>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">SGD(momentum=0.9, weight_decay=0)</td>
    <td rowspan="2">0.001</td>
    <td>52.06%<br>74.89%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>42.53%<br>66.41%</td>
  </tr>
  <tr>
    <th rowspan="2">TWN</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="2">Adam(weight_decay=0)</td>
    <td rowspan="2">0.001</td>
    <td>59.22%<br>81.60%</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
    <td>55.36%<br>78.61%</td>
  </tr>
  <tr>
    <th>TTQ</th>
    <td>2 * </td>
    <td>32</td>
    <td>Adam(weight_decay=0)</td>
    <td>0.00001</td>
    <td>43.17%<br>68.07%</td>
  </tr>
</tbody>
</table>

### ResNet-18

Hyperparameters used to train ResNet-18 with the ImageNet dataset and respective accuracy results.

The number of workers in the data loader was set to 8, the learning rate reduces 10x every 30 epochs, and the accuracy result is the best result on the validation set when training the model for 100 epochs.

The XNOR-Net quantization method uses ReLU after convolutional layers.

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
    <th rowspan="2">Batch Size</th>
    <th rowspan="2">Accuracy<br>(top-1<br>top-5)</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <th>Baseline</th>
    <td>32</td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0.0001)</td>
    <td>0.01</td>
    <td>128</td>
    <td>67.05%<br>87.66%</td>
  </tr>
  <tr>
    <th rowspan="9">QNN</th>
    <td>32</td>
    <td>32</td>
    <td>SGD(momentum=0.9, weight_decay=0)</td>
    <td>0.1</td>
    <td rowspan="9">128</td>
    <td>62.54%<br>84.45%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>Adam(weight_decay=0)</td>
    <td>0.001</td>
    <td>61.43%<br>83.31%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td>SGD(momentum=0.9, weight_decay=0)</td>
    <td>0.1</td>
    <td>60.31%<br>82.67%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td rowspan="3">Adam(weight_decay=0)</td>
    <td rowspan="2">0.001</td>
    <td>53.46%<br>77.76%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>59.09%<br>82.01%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.0001</td>
    <td>38.00%<br>63.82%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td rowspan="2">Adam(weight_decay=0)</td>
    <td rowspan="2">0.001</td>
    <td>32.95%<br>58.57%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>15.18%<br>34.75%</td>
  </tr>
  <tr>
    <th rowspan="9">DoReFa-Net</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam(weight_decay=0)</td>
    <td rowspan="6">0.001</td>
    <td rowspan="2">64</td>
    <td>62.42%<br>84.17%</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>61.38%<br>83.29%</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td>48</td>
    <td>61.11%<br>83.21%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td rowspan="2">64</td>
    <td>62.09%<br>83.90%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>62.13%<br>83.66%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td rowspan="2">128</td>
    <td>60.73%<br>82.99%</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.00001</td>
    <td>26.58%<br>49.24%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>0.001</td>
    <td>64</td>
    <td>59.53%<br>82.03%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0.0001</td>
    <td>128</td>
    <td>41.17%<br>65.77%</td>
  </tr>
  <tr>
    <th rowspan="2">XNOR-Net</th>
    <td>1</td>
    <td>32</td>
    <td>Adam(weight_decay=0)</td>
    <td>0.001</td>
    <td rowspan="2">256</td>
    <td>61.24%<br>83.33%</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>SGD(momentum=0.9, weight_decay=0)</td>
    <td>0.001</td>
    <td>49.26%<br>73.53%</td>
  </tr>
  <tr>
    <th rowspan="2">TWN</th>
    <td>32</td>
    <td>32</td>
    <td rowspan="2">SGD(momentum=0.9, weight_decay=0)</td>
    <td rowspan="2">0.1</td>
    <td rowspan="2">256</td>
    <td>62.70%<br>84.46%</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
    <td>60.59%<br>82.80%</td>
  </tr>
  <tr>
    <th>TTQ</th>
    <td>2 * </td>
    <td>32</td>
    <td>Adam(weight_decay=0)</td>
    <td>0.0001</td>
    <td>128</td>
    <td>51.62%<br>74.85%</td>
  </tr>
</tbody>
</table>

### VGG-16 (To Do: Finish)

Hyperparameters used to train VGG-16 with the ImageNet dataset and respective accuracy results.

The number of workers in the data loader was set to ..., the learning rate reduces 10x every ... epochs, and the accuracy result is the best result on the validation set when training the model for ... epochs.

The XNOR-Net quantization method uses ReLU after convolutional layers.

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
  </tr>
  <tr>
    <td>Weights</td>
    <td>Activations</td>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <td rowspan="9">QNN</td>
    <td>32</td>
    <td>32</td>
    <td>SGD</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="9">DoReFa-Net</td>
    <td>32</td>
    <td>32</td>
    <td>SGD</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>SGD</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>SGD</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td rowspan="2">XNOR-Net</td>
    <td>1</td>
    <td>32</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">TWN</td>
    <td>32</td>
    <td>32</td>
    <td>SGD</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>TTQ</td>
    <td>2 * </td>
    <td>32</td>
    <td></td>
    <td></td>
  </tr>
</tbody>
</table>