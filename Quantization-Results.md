Results and hyperparameters used to achieve said results

# Outline
...

## MNIST

### LeNet-5

Hyperparameters used to train LeNet-5 with the MNIST dataset. * - The quantization method only uses 3 of 4 possible values (ternary quantization).

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <td rowspan="9">QNN</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td rowspan="2">0.001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td rowspan="2">0.001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td rowspan="2">0.01</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="9">DoReFa-Net</td>
    <td>32</td>
    <td>32</td>
    <td>Adam</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>SGD</td>
    <td>0.1</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td rowspan="4">Adam</td>
    <td rowspan="2">0.001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td rowspan="3">SGD</td>
    <td rowspan="3">0.1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="2">XNOR-Net</td>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">Adam</td>
    <td rowspan="2">0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="2">TWN</td>
    <td>32</td>
    <td>32</td>
    <td>Adam</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
    <td>SGD</td>
    <td>0.1</td>
  </tr>
  <tr>
    <td>TTQ</td>
    <td>2 * </td>
    <td>32</td>
    <td>Adam</td>
    <td>0.01</td>
  </tr>
</tbody>
</table>

## CIFAR-10

### ResNet-20

Hyperparameters used to train ResNet-20 with the CIFAR-10 dataset. * - The quantization method only uses 3 of 4 possible values (ternary quantization).

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <td rowspan="9">QNN</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam</td>
    <td rowspan="3">0.01</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">0.01</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td rowspan="2">0.01</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="9">DoReFa-Net</td>
    <td>32</td>
    <td>32</td>
    <td>SGD</td>
    <td>0.1</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td rowspan="8">Adam</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td rowspan="3">0.001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td rowspan="2">XNOR-Net</td>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">Adam</td>
    <td rowspan="2">0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="2">TWN</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="2">Adam</td>
    <td rowspan="2">0.01</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
  </tr>
  <tr>
    <td>TTQ</td>
    <td>2 * </td>
    <td>32</td>
    <td>Adam</td>
    <td>0.001</td>
  </tr>
</tbody>
</table>

### ResNet-50

Hyperparameters used to train ResNet-50 with the CIFAR-10 dataset. * - The quantization method only uses 3 of 4 possible values (ternary quantization).

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <td rowspan="9">QNN</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="8">Adam</td>
    <td rowspan="5">0.01</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td rowspan="9">DoReFa-Net</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="8">Adam</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td rowspan="3">0.01</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>SGD</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td rowspan="2">XNOR-Net</td>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">Adam</td>
    <td rowspan="2">0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="2">TWN</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="2">Adam</td>
    <td rowspan="2">0.01</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
  </tr>
  <tr>
    <td>TTQ</td>
    <td>2 * </td>
    <td>32</td>
    <td>Adam</td>
    <td>0.001</td>
  </tr>
</tbody>
</table>

### VGG-16

Hyperparameters used to train VGG-16 with the CIFAR-10 dataset. * - The quantization method only uses 3 of 4 possible values (ternary quantization).

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <td rowspan="9">QNN</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="4">SGD</td>
    <td rowspan="4">0.01</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td rowspan="2">SGD</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td rowspan="9">DoReFa-Net</td>
    <td>32</td>
    <td>32</td>
    <td>SGD</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td rowspan="3">Adam</td>
    <td rowspan="2">0.00001</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td>0.0001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
    <td>SGD</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>Adam</td>
    <td>0.00001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td rowspan="2">SGD</td>
    <td>0.1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0.01</td>
  </tr>
  <tr>
    <td rowspan="2">XNOR-Net</td>
    <td>1</td>
    <td>32</td>
    <td rowspan="2">Adam</td>
    <td rowspan="2">0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="2">TWN</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="2">SGD</td>
    <td rowspan="2">0.01</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
  </tr>
  <tr>
    <td>TTQ</td>
    <td>2 * </td>
    <td>32</td>
    <td>-</td>
    <td>-</td>
  </tr>
</tbody>
</table>

## ImageNet

### AlexNet

Hyperparameters used to train AlexNet with the ImageNet dataset. * - The quantization method only uses 3 of 4 possible values (ternary quantization).

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <td rowspan="9">QNN</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam</td>
    <td rowspan="9">0.001</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="9">DoReFa-Net</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam</td>
    <td rowspan="5">0.0001</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.00001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>0.0001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0.00001</td>
  </tr>
  <tr>
    <td>XNOR-Net</td>
    <td>1</td>
    <td>32</td>
    <td>SGD</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>1</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">TWN</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="2">Adam</td>
    <td rowspan="2">0.001</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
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

### ResNet-18

Hyperparameters used to train ResNet-18 with the ImageNet dataset. * - The quantization method only uses 3 of 4 possible values (ternary quantization).

<table>
<thead>
  <tr>
    <th rowspan="2">Method</th>
    <th colspan="2">Quantization Bit Width</th>
    <th rowspan="2">Optimizer</th>
    <th rowspan="2">Initial LR</th>
  </tr>
  <tr>
    <th>Weights</th>
    <th>Activations</th>
  </tr>
</thead>
<tbody align="center">
  <tr>
    <td rowspan="9">QNN</td>
    <td>32</td>
    <td>32</td>
    <td>SGD</td>
    <td>0.1</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
    <td>Adam</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
    <td>SGD</td>
    <td>0.1</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
    <td rowspan="3">Adam</td>
    <td rowspan="2">0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
    <td>0.0001</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td rowspan="2">Adam</td>
    <td rowspan="2">0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr>
    <td rowspan="9">DoReFa-Net</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="9">Adam</td>
    <td rowspan="6">0.001</td>
  </tr>
  <tr>
    <td>8</td>
    <td>8</td>
  </tr>
  <tr>
    <td>4</td>
    <td>4</td>
  </tr>
  <tr>
    <td>2</td>
    <td>32</td>
  </tr>
  <tr>
    <td>1</td>
    <td>32</td>
  </tr>
  <tr>
    <td>2</td>
    <td>2</td>
  </tr>
  <tr>
    <td>2</td>
    <td>1</td>
    <td>0.00001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>0.0001</td>
  </tr>
  <tr>
    <td rowspan="2">XNOR-Net</td>
    <td>1</td>
    <td>32</td>
    <td>Adam</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td>1</td>
    <td>1</td>
    <td>SGD</td>
    <td>0.001</td>
  </tr>
  <tr>
    <td rowspan="2">TWN</td>
    <td>32</td>
    <td>32</td>
    <td rowspan="2">SGD</td>
    <td rowspan="2">0.1</td>
  </tr>
  <tr>
    <td>2 * </td>
    <td>32</td>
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

### VGG-16

Hyperparameters used to train VGG-16 with the ImageNet dataset. * - The quantization method only uses 3 of 4 possible values (ternary quantization).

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