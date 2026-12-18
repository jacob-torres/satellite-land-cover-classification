# Satellite Land-Cover Classification

Convolutional filters versus a recurrent reader on EuroSAT satellite tiles.

Can a small neural network tell what is growing on a piece of land from a 64 by 64 pixel satellite picture?

## Results

All test numbers are on 600 held-out tiles, 120 for each of 5 vegetation classes.

- Chosen model: a small convolutional network, 46,053 trainable numbers.
- Test accuracy: 82.2 percent.
- Always guessing the most common class: 20.0 percent.
- Logistic regression on raw pixels: 51.3 percent.
- Validation accuracy over three random starts: mean 82.3 percent, spread 2.0 points.
- Recurrent alternative (GRU reading one row at a time): validation mean 72.9 percent.
- Hardest pair to separate: herbaceous vegetation and permanent crop.
- Sampling noise on 600 test tiles is roughly plus or minus 3 points.

## What is in the notebook

- Two baselines: the floor and a straight line (logistic regression).
- Two PyTorch networks, each trained at two sizes, then from three random starts.
- Model choice using validation data only, then one look at the test data.
- Error analysis by class.
- Blank tests that show what each network relies on.
- Limitations, and next steps in priority order.

Every interpretation is labeled with a confidence level, the reason, and the most plausible alternative.

## Run it

```
pip install -r requirements.txt
jupyter notebook satellite-land-cover-cnn-vs-rnn.ipynb
```

The first run downloads the EuroSAT archive (94.3 MB) and caches 4,000 tiles in a local file.
A fingerprint check confirms the tiles match the ones behind the reported numbers.
The full run, including the download, took about 8 minutes on a laptop CPU with 2 threads.
The reported numbers come from numpy 2.5.3, scikit-learn 1.10.0 and torch 2.16.0 (CPU). Other versions can shift scores by a point or two.

## Data and credit

EuroSAT dataset courtesy of Patrick Helber, Benjamin Bischke, Andreas Dengel and Damian Borth (2019), retrieved from GitHub.
License: MIT. See the [dataset repository](https://github.com/phelber/EuroSAT).

Helber, P., Bischke, B., Dengel, A., Borth, D. "EuroSAT: A novel dataset and deep learning benchmark for land use and land cover classification." IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, 2019.

## Author

Jacob Torres
