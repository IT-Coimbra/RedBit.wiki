# Outline

1. [AlexNet](https://github.com/IT-Coimbra/RedBit/wiki/CNN-Architectures-Trained-With-ImageNet#alexnet)
2. [ResNet-18](https://github.com/IT-Coimbra/RedBit/wiki/CNN-Architectures-Trained-With-ImageNet#resnet-18)
3. [VGG-16](https://github.com/IT-Coimbra/RedBit/wiki/CNN-Architectures-Trained-With-ImageNet#vgg-16)

# AlexNet

<table>
<tbody align="center">
  <tr>
    <td colspan="3">input: 3x227x227(RGB image)</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 3x96x11x11</td>
    <td>stride=4; padding=0</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 96</td>
  </tr>
  <tr>
    <td>Max Pooling</td>
    <td>kernel: 3x3</td>
    <td>stride=2</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 96x256x5x5</td>
    <td>stride=1; padding=2</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 256</td>
  </tr>
  <tr>
    <td>Max Pooling</td>
    <td>kernel: 3x3</td>
    <td>stride=2</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td colspan="2">kernel: 256x384x3x3</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 384</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 384x384x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 384</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 384x256x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 256</td>
  </tr>
  <tr>
    <td>Max Pooling</td>
    <td>kernel: 3x3</td>
    <td>stride=2</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td colspan="3">reshape: 256x6x6 =&gt; 9216x1</td>
  </tr>
  <tr>
    <td>Fully Connected Layer</td>
    <td colspan="2">kernel: 9216x4096</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 4096</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Dropout</td>
    <td colspan="2">probability: 0.5</td>
  </tr>
  <tr>
    <td>Fully Connected Layer</td>
    <td colspan="2">kernel: 4096x4096</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 4096</td>
  </tr>
  <tr>
    <td>ReLU (non-linearity)</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Dropout</td>
    <td colspan="2">probability: 0.5</td>
  </tr>
  <tr>
    <td>Fully Connected Layer</td>
    <td colspan="2">kernel: 4096x1000</td>
  </tr>
  <tr>
    <td>Batch Normalization</td>
    <td colspan="2">features: 1000</td>
  </tr>
</tbody>
</table>

# ResNet-18

<table>
<tbody align="center">
  <tr>
    <td colspan="5">input: 3x227x227 (RGB image)</td>
  </tr>
  <tr>
    <td colspan="3">Convolutional Layer</td>
    <td>kernel: 3x64x7x7</td>
    <td>stride=2; padding=3</td>
  </tr>
  <tr>
    <td colspan="3">Batch Normalization</td>
    <td colspan="2">features: 64</td>
  </tr>
  <tr>
    <td colspan="3">ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td colspan="3">Max Pooling</td>
    <td>kernel: 3x3</td>
    <td>stride=2; padding=1</td>
  </tr>
  <tr>
    <td rowspan="12">First<br>Group</td>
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
    <td rowspan="13">Second<br>Group</td>
    <td rowspan="7">Basic Block</td>
    <td>Convolutional Layer</td>
    <td>kernel: 64x128x3x3</td>
    <td>stride=2; padding=1</td>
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
    <td>(Downsample)</td>
    <td>kernel: 64x128x1x1</td>
    <td>stride=2; padding=0</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="6">Basic Block</td>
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
    <td rowspan="13">Third<br>Group</td>
    <td rowspan="7">Basic Block</td>
    <td>Convolutional Layer</td>
    <td>kernel: 128x256x3x3</td>
    <td>stride=2; padding=1</td>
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
    <td>(Downsample)</td>
    <td>kernel: 128x256x1x1</td>
    <td>stride=2; padding=0</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="6">Basic Block</td>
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
    <td rowspan="13">Fourth<br>Group</td>
    <td rowspan="7">Basic Block</td>
    <td>Convolutional Layer</td>
    <td>kernel: 256x512x3x3</td>
    <td>stride=2; padding=1</td>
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
    <td>(Downsample)</td>
    <td>kernel: 256x512x1x1</td>
    <td>stride=2; padding=0</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="6">Basic Block</td>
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
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="3">Average Pooling</td>
    <td>kernel: 7x7</td>
    <td>stride=7</td>
  </tr>
  <tr>
    <td colspan="5">reshape: 512x1x1 =&gt; 512x1</td>
  </tr>
  <tr>
    <td colspan="3">Fully Connected Layer</td>
    <td colspan="2">kernel: 512x1000</td>
  </tr>
</tbody>
</table>

Note: ResNet-34 and ResNet-50 are also implemented in code but not yet explored.

# VGG-16

<table>
<tbody align="center">
  <tr>
    <td colspan="3">input: 3x227x227 (RGB image)</td>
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
    <td>kernel: 128128x3x3</td>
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
    <td>kernel: 256x2563x3</td>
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
    <td>Adaptive Average Pooling</td>
    <td colspan="2">output size: 7x7</td>
  </tr>
  <tr>
    <td colspan="3">reshape: 512x7x7 =&gt; 25088x1</td>
  </tr>
  <tr>
    <td>Fully Connected Layer</td>
    <td colspan="2">kernel: 25088x4096</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Fully Connected Layer</td>
    <td colspan="2">kernel: 4096x4096</td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Fully Connected Layer</td>
    <td colspan="2">kernel: 4096x1000</td>
  </tr>
</tbody>
</table>

Note: VGG-11, VGG-13 and VGG-19 are also implemented in code but not yet explored.