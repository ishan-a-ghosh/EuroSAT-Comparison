# EuroSAT-Comparison
Comparison of traditional ML techniques and convolutional neural networks on accuracy in classifying EuroSAT image data.

[Read the notebook](EuroSAT.ipynb)

## Can a classifier tell highways from rivers?

In a 64 × 64 satellite image, both can look like a narrow strip cutting through fields or forest. Highway and river were the pair that both of our best models confused most often across the ten EuroSAT classes.

We compared logistic regression, k-nearest neighbors, a random forest and a support vector machine (SVM) using 238 color and edge features. For the neural network, we froze a ResNet-50 backbone pretrained on ImageNet and trained a classification head on its features.

### Results on 991 held-out images

| Model | Accuracy | Macro F1 |
| --- | ---: | ---: |
| RBF SVM | 85.57% | 84.93% |
| ResNet-50 with a trained classification head | 93.50% | 93.27% |

We chose each model's settings on the validation set. The neural network scores are the average of three runs with seeds 301, 423 and 679. The highest mean validation accuracy came from ReLU, a learning rate of 0.0005 and a dropout rate of 0.3, without augmentation.

## Running the notebook

1. Install the [Python dependencies](requirements.txt) in a fresh environment with `python -m pip install -r requirements.txt`.
2. Put the [EuroSAT RGB images](https://universe.roboflow.com/eurosatproject/eurosat-zx4uz) in `EuroSAT/train`, `EuroSAT/valid` and `EuroSAT/test` with one folder per class in each split. To use a different location, set `EUROSAT_ROOT` to the directory containing the three splits.
3. Run `jupyter lab EuroSAT.ipynb`. The first ResNet-50 run downloads the pretrained weights. To try the neural network on a stratified 10% sample, set `QUICK_TEST=1` before starting Jupyter.

The dataset and results workbook are separate from this repository. The project used a custom split of 7,918 training, 991 validation and 991 test images. The first code cell documents how we made that split. The classical models check the split counts and tile IDs. The last comparison cell reads the original 60 runs from `model results.xlsx` in the data directory. Skip that cell if you do not have the workbook.
