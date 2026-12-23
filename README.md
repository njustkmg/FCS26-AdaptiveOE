# AOE: Exhaustive Out-of-Distribution Detection via Recalibrating Outlier Labels

## Declaration

[Correction to an author name in the references (PDF)](./Declaration.pdf)

## Dataset Preparation

The experiment is conducted based on the authoritative benchmarks provided by [OpenOOD v1.5](https://github.com/Jingkang50/OpenOOD), which include a variety of ID, Near-OOD, and Far-OOD datasets for comprehensive evaluation:

> - ID: CIFAR-10
>      > Near-OOD: `CIFAR-100`, `TinyImageNet`;<br>
>      > Far-OOD: `MNIST`, `SVHN`, `Texture`, `Places365`;<br>
> - ID: CIFAR-100
>      > Near-OOD: `CIFAR-10`, `TinyImageNet`;<br>
>      > Far-OOD: `MNIST`, `SVHN`, `Texture`, `Places365`;<br>
> - ID: ImageNet-200
>      > Near-OOD: `SSB-hard`, `NINCO`;<br>
>      > Far-OOD: `iNaturalist`, `Texture`, `OpenImage-O`;<br>


## Preliminaries
It is run under Ubuntu Linux 18.04 and Python 3.8.19 environment, and requires some packages to be installed.
* [PyTorch](https://pytorch.org/)
* [numpy](http://www.numpy.org/)

## Run

### 1. CIFAR-10 Benchmark

```
sh scripts/ood/oe/cifar10_train_oe.sh
```

### 2. CIFAR-100 Benchmark

```
sh scripts/ood/oe/cifar100_train_oe.sh
```

### 3. ImageNet-200 Benchmark

```
sh scripts/ood/oe/imagnet200_train_oe.sh
```
