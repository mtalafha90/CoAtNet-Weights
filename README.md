# CoAtNet weights

Pretrained weights for the [CoAtNet](https://arxiv.org/abs/2106.04803) networks built by the
CoAtNet paclet for the Wolfram Language. The files are in the
[releases](https://github.com/mtalafha90/CoAtNet-Weights/releases); the paclet downloads them with

```wolfram
net = CoAtNetPretrained["CoAtNet-0", "CIFAR-100"]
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
0.00005, and random crops (from images padded by 4 pixels) and flips. The test images were used
only to report accuracy, not to choose settings.

The input encoder normalises with the ImageNet mean and variance, as every network from the
paclet does. CIFAR-100 images are small, so these weights are most useful for small images or
as a starting point to fine-tune; they are not a substitute for weights trained on ImageNet.

## Licence

MIT, see [LICENSE](LICENSE). CIFAR-100 is described in A. Krizhevsky, *Learning Multiple
Layers of Features from Tiny Images*, 2009.
