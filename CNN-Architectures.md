# To do: Outline
...
...

# MNIST

## LeNet-5

<table>
<tbody align="center">
  <tr>
    <td colspan="3">input: 28x28x1 (grey-level image)</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 20x 5x5x1</td>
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
    <td>kernel: 50x 5x5x20</td>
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
    <td colspan="2">kernel: 500x1 </td>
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
    <td colspan="2">kernel: 250x1 </td>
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
    <td colspan="2">kernel: 10x1 </td>
  </tr>
</tbody>
</table>

# CIFAR-10

## ResNet

<table>
<tbody align="center">
  <tr>
    <td colspan="4">input: 32x32x3 (RGB image)</td>
  </tr>
  <tr>
    <td colspan="2">Convolutional Layer</td>
    <td>kernel: 16x 3x3x3</td>
    <td>stride=1; padding=1</td>
  </tr>
  <tr>
    <td colspan="2">Batch Normalization</td>
    <td colspan="2">features: 16</td>
  </tr>
  <tr>
    <td colspan="2">ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td rowspan="6">Nx</td>
    <td>Convolutional Layer</td>
    <td>kernel: 16x 3x3x16</td>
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
    <td>kernel: 16x 3x3x16</td>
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
    <td rowspan="7">Nx</td>
    <td>Convolutional Layer</td>
    <td>kernel: 32x 3x3x16</td>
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
    <td>(Downsample)</td>
    <td>kernel: 32x 1x1x16</td>
    <td>stride=2; padding=0</td>
  </tr>
  <tr>
    <td rowspan="7">Nx</td>
    <td>Convolutional Layer</td>
    <td>kernel: 64x 3x3x32</td>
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
    <td>kernel: 64x 3x3x64</td>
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
    <td>(Downsample)</td>
    <td>kernel: 64x 1x1x32</td>
    <td>stride=2; padding=0</td>
  </tr>
  <tr>
    <td colspan="2">Average Pooling</td>
    <td>kernel: 8x8</td>
    <td>stride=8</td>
  </tr>
  <tr>
    <td colspan="4">reshape: 64x1x1 =&gt; 64x1</td>
  </tr>
  <tr>
    <td colspan="2">Fully Connected Layer</td>
    <td colspan="2">kernel: 10x1 </td>
  </tr>
</tbody>
</table>

## VGG-16

<table>
<tbody align="center">
  <tr>
    <td colspan="3">input: 32x32x3 (RGB image)</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 64x 3x3x3</td>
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
    <td>kernel: 64x 3x3x64</td>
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
    <td>kernel: 128x 3x3x64</td>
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
    <td>kernel: 128x 3x3x128</td>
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
    <td>kernel: 256x 3x3x128</td>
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
    <td>kernel: 256x 3x3x256</td>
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
    <td>kernel: 256x 3x3x256</td>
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
    <td>kernel: 512x 3x3x256</td>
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
    <td>kernel: 512x 3x3x512</td>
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
    <td>kernel: 512x 3x3x512</td>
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
    <td>kernel: 512x 3x3x512</td>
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
    <td>kernel: 512x 3x3x512</td>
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
    <td>kernel: 512x 3x3x512</td>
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
    <td colspan="2">kernel: 4096x1 </td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Fully Connected layer</td>
    <td colspan="2">kernel: 4096x1 </td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Fully Connected layer</td>
    <td colspan="2">kernel: 10x1 </td>
  </tr>
</tbody>
</table>

# ImageNet

## AlexNet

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

## ResNet-18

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

## VGG-16

<table>
<tbody align="center">
  <tr>
    <td colspan="3">input: 227x227x3 (RGB image)</td>
  </tr>
  <tr>
    <td>Convolutional Layer</td>
    <td>kernel: 64x 3x3x3</td>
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
    <td>kernel: 64x 3x3x64</td>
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
    <td>kernel: 128x 3x3x64</td>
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
    <td>kernel: 128x 3x3x128</td>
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
    <td>kernel: 256x 3x3x128</td>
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
    <td>kernel: 256x 3x3x256</td>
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
    <td>kernel: 256x 3x3x256</td>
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
    <td>kernel: 512x 3x3x256</td>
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
    <td>kernel: 512x 3x3x512</td>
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
    <td>kernel: 512x 3x3x512</td>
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
    <td>kernel: 512x 3x3x512</td>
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
    <td>kernel: 512x 3x3x512</td>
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
    <td>kernel: 512x 3x3x512</td>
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
    <td>Fully Connected layer</td>
    <td colspan="2">kernel: 4096x1 </td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Fully Connected layer</td>
    <td colspan="2">kernel: 4096x1 </td>
  </tr>
  <tr>
    <td>ReLU</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>Fully Connected layer</td>
    <td colspan="2">kernel: 1000x1 </td>
  </tr>
</tbody>
</table>