# CoAtNet weights

Pretrained weights for the [CoAtNet](https://arxiv.org/abs/2106.04803) networks built by the
CoAtNet paclet for the Wolfram Language. The files are in the
[releases](https://github.com/mtalafha90/CoAtNet-Weights/releases); the paclet downloads them with

```wolfram
net = CoAtNetPretrained["CoAtNet-0", "CIFAR-100"]
net = CoAtNetPretrained["CoAtNet-0-rw", "ImageNet-1k"]
net = CoAtNetPretrained["CoAtNet-0-rw", "CIFAR-100"]
```

and checks each file against its SHA-256 checksum before use.

## CoAtNet-0, CIFAR-100

| | |
|---|---|
| File | `CoAtNet-0_CIFAR-100_64.wlnet` (94.9 MB), release `coatnet-0-cifar100-v1` |
| SHA-256 | `0daee8f4274aee75be2cee9f593aa1b4a7fa35454ecde9477fa0aef6fbe2de5f` |
| Network | CoAtNet-0, 64 x 64 RGB input, 100 classes, 23.7 million parameters |
| Data | CIFAR-100 training set, 50,000 images of 32 x 32 pixels, scaled to 64 x 64 |
| Held-out accuracy | 76.0% top-1, 91.8% top-5 on the 10,000 CIFAR-100 test images |

Trained from scratch, without any other pretrained weights, for 100 passes over the training
images on one NVIDIA RTX A4500 Laptop GPU (2 hours 39 minutes) with Wolfram Engine 15.0:
Adam with learning rate 0.001, a linear warm-up over the first 5% of the batches and a cosine
decay, batch size 128, label smoothing 0.1, stochastic depth up to 0.1, L2 regularisation
0.00005, and random crops (from images padded by 4 pixels) and flips. The test images were not
used to adjust the weights, but they were used to choose the best of the 100 passes, so the
accuracy on completely new images may be slightly lower.

The input encoder normalises with the ImageNet mean and variance, as every network from the
paclet does. CIFAR-100 images are small, so these weights are most useful for small images or
as a starting point to fine-tune; they are not a substitute for weights trained on ImageNet.

## ImageNet-1k, converted from timm

Release `timm-coatnet-rw-v1` holds the ImageNet weights of four CoAtNet networks from
[PyTorch Image Models (timm)](https://github.com/huggingface/pytorch-image-models), trained by
Ross Wightman, converted to Wolfram networks. They use the paclet's `-rw` variants, which
reproduce timm's design (it differs from the paper's in several details).

| File | timm model | Size | SHA-256 | ImageNet top-1 / top-5 |
|---|---|---|---|---|
| `CoAtNet-Nano-rw_ImageNet-1k_224.wlnet` | `coatnet_nano_rw_224.sw_in1k` | 61.0 MB | `fca55f518e12bb084d421bd36db0aaa0a124622c63d0d4ac7a7ade89672c58e7` | 81.7% / 95.7% |
| `CoAtNet-0-rw_ImageNet-1k_224.wlnet` | `coatnet_0_rw_224.sw_in1k` | 110.2 MB | `0b363aaf12262c6200a039d4e90cf7b1635e1d139baff3025c7a4190e46b7cfe` | 82.4% / 95.8% |
| `CoAtNet-1-rw_ImageNet-1k_224.wlnet` | `coatnet_1_rw_224.sw_in1k` | 167.8 MB | `5824cbbc80138b2d035d23d1a5182557d36a66ee8112288640558b8c4ea34dbe` | 83.6% / 96.4% |
| `CoAtNet-2-rw_ImageNet-1k_224.wlnet` | `coatnet_2_rw_224.sw_in12k_ft_in1k` | 296.4 MB | `416b50a69d880b6ad3e120569988c024a843d3bcd0768606c6c4757f60faf861` | 86.6% / 97.9% |

The accuracies are timm's own, on the 50,000 ImageNet validation images with timm's
preprocessing (resize and centre crop). The converted networks give the same logits as timm
to within 2e-5 on a reference input (converted with timm 1.0.31 and Wolfram Engine 15.0).
Each takes a 224 x 224 RGB image and outputs one of the 1,000 ImageNet class names.

## CoAtNet-0-rw, CIFAR-100, fine-tuned from ImageNet-1k

| | |
|---|---|
| File | `CoAtNet-0-rw_CIFAR-100_128.wlnet` (107.0 MB), release `coatnet-0-rw-cifar100-v1` |
| SHA-256 | `95391900dcebd79952595556748dab6525808ade843b995900dbe77584495c9a` |
| Network | CoAtNet-0-rw, 128 x 128 RGB input, 100 classes, 26.7 million parameters |
| Started from | `CoAtNet-0-rw_ImageNet-1k_224.wlnet` above (timm's `coatnet_0_rw_224.sw_in1k`) |
| Held-out accuracy | 89.7% top-1, 98.2% top-5 on the 10,000 CIFAR-100 test images |

The ImageNet weights were resized to 128 x 128 input, given a new 100-class classifier, and
trained for 15 passes over the CIFAR-100 training images with Adam (learning rate 0.0001,
otherwise the recipe of the CoAtNet-0 network above), in about 70 minutes on the same GPU. The
last pass was run from the checkpoint of pass 14. The file is the network after the last pass;
the test images were used only to report accuracy.

ImageNet was released for non-commercial research only. timm's author advises users to assume
that this also applies to weights trained on it, and to take legal advice before using them in
a commercial product. That applies to this network and to the ImageNet-1k networks above.

## Licence

MIT, see [LICENSE](LICENSE), except the files of releases `timm-coatnet-rw-v1` and
`coatnet-0-rw-cifar100-v1`, which are derived from timm's weights and are under the Apache License 2.0: see [NOTICE](NOTICE) and
[LICENSE-APACHE-2.0](LICENSE-APACHE-2.0). CIFAR-100 is described in A. Krizhevsky, *Learning Multiple
Layers of Features from Tiny Images*, 2009.
