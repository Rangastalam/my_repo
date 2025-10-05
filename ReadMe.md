1) Setup Instructions

Clone the repository (or upload to Google Colab)
If using Colab, upload the vehicle_classification folder to your drive.

Install required Python packages

pip install tensorflow==2.12
pip install scikit-learn
pip install matplotlib
pip install opencv-python
pip install tf2onnx



2) Load and preprocess the dataset

The vehicle_dataset_clean folder should have train/ and val/ directories, each containing subfolders for the 12 vehicle classes.

The preprocessing notebook handles:

Removing corrupted and blurry images

Resizing images to 224x224

Normalizing and augmenting images


3) Training the Model

Open the notebook vehicle_classification.ipynb.

Configure training parameters:

Batch size: 32

Epochs: 20–30 (early stopping applied)

Learning rate: 1e-4 initially, then optionally 1e-5 for fine-tuning

Run all cells to train the model.

Fine-tuning and hyperparameter steps:

Unfreeze top layers of MobileNetV2

Apply class weights for imbalance

Reduce learning rate during fine-tuning



4) Evaluating the Model

After training, run the evaluation section in the notebook.

Metrics reported: accuracy, precision, recall, F1-score, mAP

Confusion matrix and learning curves are also plotted.