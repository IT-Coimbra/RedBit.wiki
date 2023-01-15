# Outline:
1. [ResNet](https://github.com/IT-Coimbra/RedBit/wiki/CNN-Architectures-Trained-With-CIFAR-10#resnet)
2. [VGG-16](https://github.com/IT-Coimbra/RedBit/wiki/CNN-Architectures-Trained-With-CIFAR-10#vgg-16)

# ResNet

ResNet-20 and ResNet-50 are represented in the following table with N=3 for ResNet-20 and N=8 for ResNet-50.

<table>
<tbody align="center">
  <tr>
    <td colspan="6">input: 3x32x32 (RGB image)</td>
  </tr>
  <tr>
    <td colspan="4">Convolutional Layer</td>
    <td>kernel: 3x16x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td colspan="4">Batch Normalization</td>
    <td colspan="2">features: 16</td>
  </tr>
  <tr>
    <td colspan="4">ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td rowspan="6">First<br>Group</td>
    <td rowspan="6">(N)x</td>
    <td rowspan="6">Basic Block</td>
    <td>Convolutional Layer</td>
    <td>kernel: 16x16x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 16</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 16x16x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 16</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td rowspan="13">Second<br>Group</td>
    <td rowspan="7">1x</td>
    <td rowspan="7">Basic Block</td>
    <td>Convolutional Layer</td>
    <td>kernel: 16x32x3x3</td>
    <td>stride=2; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 32</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 32x32x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 32</td>
  </tr>
  <tr>
    <td>(Downsample)</td>
    <td>kernel: 16x32x1x1</td>
    <td>stride=2; padding=0</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td rowspan="6">(N-1)x</td>
    <td rowspan="6">Basic Block</td>
    <td>Convolutional Layer</td>
    <td>kernel: 32x32x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 32</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 32x 3x3x32</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 32</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td rowspan="13">Third<br>Group</td>
    <td rowspan="7">1x</td>
    <td rowspan="7">Basic Block</td>
    <td>Convolutional Layer</td>
    <td>kernel: 32x64x3x3</td>
    <td>stride=2; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 64</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 64x64x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 64</td>
  </tr>
  <tr>
    <td>(Downsample)</td>
    <td>kernel: 32x64x1x1</td>
    <td>stride=2; padding=0</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td rowspan="6">(N-1)x</td>
    <td rowspan="6">Basic Block</td>
    <td>Convolutional Layer</td>
    <td>kernel: 64x64x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 64</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 64x64x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 64</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td colspan="4">Average Pooling</td>
    <td>kernel: 8x8</td>
    <td>stride=8</td>
  </tr>
  <tr>
    <td colspan="6">reshape: 64x1x1 =&gt; 64x1</td>
  </tr>
  <tr>
    <td colspan="4">Fully Connected Layer</td>
    <td colspan="2">kernel: 64x10</td>
  </tr>
</tbody>
</table>

Note: Different ResNet depths are available but not explored, for example, ResNet-56. The only criteria is to obey the constraint N=int((x-2)/6), where x is the number of layers the user intends to use, i.e., N must be an integer. The final number of effective layers will be l=N*6+2.

# VGG-16

<table>
<tbody align="center">
  <tr>
    <td colspan="3">input: 3x32x32 (RGB image)</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 3x64x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 64</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 64x64x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 64</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Max Pooling</td>
    <td>kernel: 2x2</td>
    <td>stride=2</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 64x128x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 128</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 128x128x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 128</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Max Pooling</td>
    <td>kernel: 2x2</td>
    <td>stride=2</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 128x256x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 256</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 256x256x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 256</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 256x256x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 256</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Max Pooling</td>
    <td>kernel: 2x2</td>
    <td>stride=2</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 256x512x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 512</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 512x512x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 512</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 512x512x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 512</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Max Pooling</td>
    <td>kernel: 2x2</td>
    <td>stride=2</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 512x512x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 512</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 512x512x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 512</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 512x512x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 512</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Max Pooling</td>
    <td>kernel: 2x2</td>
    <td>stride=2</td>
  </tr>
  <tr>
    <td>Average Pooling</td>
    <td>kernel: 1x1</td>
    <td>stride=1</td>
  </tr>
  <tr>
    <td colspan="3">reshape: 512x1x1 =&gt; 512x1</td>
  </tr>
  <tr>
    <td>Fully Connected layer</td>
    <td colspan="2">kernel: 512x4096</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Fully Connected layer</td>
    <td colspan="2">kernel: 4096x4096</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Fully Connected layer</td>
    <td colspan="2">kernel: 4096x10</td>
  </tr>
</tbody>
</table>

Note: VGG-11, VGG-13, and VGG-19 are also implemented in code but not yet explored.