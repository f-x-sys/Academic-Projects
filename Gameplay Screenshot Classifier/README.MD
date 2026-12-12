# Gameplay Screenshot Degradation Classifier

A PyTorch project that classifies a gameplay screenshot as **unchanged, blurred, compressed, or darkened**. “Unchanged” means the project applied no additional transformation.

## Why it matters

Game QA teams could use this approach to flag screenshots for human review. The project explores whether a model can recognize visual changes in screenshots from games it has never seen during training.

## How it works

1. Select 1,000 original screenshots from PlayMyData and split them by game into training, validation, and test sets.
2. Generate four labeled versions of each screenshot while keeping all versions in the same split.
3. Train three CNN configurations and compare them with a baseline that uses brightness, contrast, and edge strength.
4. Select the CNN with the highest moderate-validation macro-F1, then evaluate it at mild, moderate, and strong degradation levels.

## Results

The Colab run selected the larger CNN trained on moderate degradation. It achieved **65.67% accuracy** and **0.633 macro-F1** on the moderate test set. Mild changes were harder to recognize, and the model often confused unchanged screenshots with compressed ones. These results apply to controlled transformations of low-resolution screenshots.

## Run the notebook

Open the notebook in Google Colab and extract `requirements.zip`. When prompted, upload `source_splits.csv`, `selected_images.zip`, `experiment_summary.json`, and `selected_cnn.pt`. Set `RETRAIN_MODELS = True` to train and evaluate from scratch.

Dataset: [PlayMyData](https://zenodo.org/records/10797761).