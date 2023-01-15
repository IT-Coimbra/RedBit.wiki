# Outline

1. [LeNet-5](https://github.com/IT-Coimbra/RedBit/wiki/CNN-Architectures-Trained-With-MNIST#lenet-5)

# LeNet-5

<table>
<tbody align="center">
  <tr>
    <td colspan="3">input: 1x28x28 (grey-level image)</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 1x20x5x5</td>
    <td>stride=1; padding=0</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 20</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Average Pooling</td>
    <td>kernel: 2x2</td>
    <td>stride=2</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 20x50x5x5</td>
    <td>stride=1; padding=0</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 50</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Average Pooling</td>
    <td>kernel: 2x2</td>
    <td>stride=2</td>
  </tr>
  <tr>
    <td colspan="3">reshape: 50x4x4 =&gt; 800x1</td>
  </tr>
  <tr>
    <td>Fully Connected Layer</td>
    <td colspan="2">kernel: 800x500</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 500</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Fully Connected Layer</td>
    <td colspan="2">kernel: 500x250</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 500</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Fully Connected Layer</td>
    <td colspan="2">kernel: 250x10</td>
  </tr>
</tbody>
</table>