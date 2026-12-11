Deep Learning Lab – Artificial Neural Network Experiments
This repository contains five Jupyter Notebook experiments developed to study and apply Artificial Neural Networks (ANNs) to image classification, text classification, regression, multiclass classification, and hyperparameter analysis.
Experiments
No.	Notebook	Problem	Dataset	Main concepts
1	Experiment_1_MNIST_Digit_Recognition_ANN (2).ipynb	Handwritten digit recognition (10 classes)	MNIST (tf.keras.datasets.mnist)	Image normalization, flattening, dense layers, ReLU, softmax, Adam, categorical cross-entropy, accuracy and confusion matrix
2	Experiment_2_SMS_Spam_Classification_ANN (2).ipynb	SMS spam vs. non-spam classification	SMS message dataset loaded from a TSV file	Text cleaning, TF-IDF vectorization, dropout, sigmoid output, binary cross-entropy, precision, recall, F1-score and ROC analysis
3	Experiment_3_House_Price_Prediction_ANN.ipynb	House-value prediction	California Housing dataset (sklearn.datasets.fetch_california_housing)	Feature exploration, standardization, dense regression network, Adam, MSE, MAE, RMSE and R²
4	Experiment_4_Iris_Multiclass_Classification_ANN.ipynb	Iris species classification (3 classes)	Iris dataset (sklearn.datasets.load_iris)	One-hot encoding, standardization, dense layers, softmax, categorical cross-entropy, classification report, confusion matrix and PCA visualization
5	Experiment_5_Hyperparameters_Effect_ANN.ipynb	Study of hyperparameter effects on ANN performance	Breast Cancer Wisconsin dataset (sklearn.datasets.load_breast_cancer)	Comparing hidden-layer count, neurons, learning rate, batch size, epochs and dropout; training/validation curves and overfitting/underfitting diagnosis


Repository structure
Class-Room-Deep-Learning-Project/
├── README.md
├── Experiment_1_MNIST_Digit_Recognition_ANN (2).ipynb
├── Experiment_2_SMS_Spam_Classification_ANN (2).ipynb
├── Experiment_3_House_Price_Prediction_ANN.ipynb
├── Experiment_4_Iris_Multiclass_Classification_ANN.ipynb
└── Experiment_5_Hyperparameters_Effect_ANN.ipynb
Technology stack
- Python
- Jupyter Notebook
- TensorFlow / Keras
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- WordCloud (used in the SMS spam notebook)
Setup
1. Clone the repository
git clone https://github.com/Sakku0saq/Class-Room-Deep-Learning-Project.git
cd Class-Room-Deep-Learning-Project
2. Create and activate a virtual environment (recommended)
Windows (Git Bash):
python -m venv .venv
source .venv/Scripts/activate
Windows (Command Prompt):
python -m venv .venv
.venv\Scripts\activate
3. Install dependencies
python -m pip install --upgrade pip
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn wordcloud jupyter
If TensorFlow installation fails, check the TensorFlow installation documentation for the supported Python version and platform configuration: https://www.tensorflow.org/install
4. Launch Jupyter Notebook
jupyter notebook
Open the notebook for the experiment you want to run and execute its cells in order.
Dataset notes
- MNIST: Keras downloads the dataset automatically the first time it is requested.
- SMS Spam: The notebook reads its TSV dataset from a public GitHub raw URL, so an internet connection is required when loading the data.
- California Housing: Scikit-learn fetches the dataset when fetch_california_housing() is called; an internet connection may be required on the first run.
- Iris and Breast Cancer Wisconsin: These datasets are provided through scikit-learn and are loaded using its dataset utilities.
Evaluation and visualizations
Depending on the experiment, the notebooks include data exploration, training and validation curves, test-set evaluation, confusion matrices, classification reports, prediction comparisons, residual analysis, and hyperparameter comparison plots.

The notebooks define the models and evaluation procedures. Actual metric values should be taken from a successful execution of the corresponding notebook; this README does not claim benchmark results.
Notes
- Run each notebook from top to bottom so that variables, preprocessing steps, and trained models are initialized in the correct order.
- The notebooks use TensorFlow/Keras for ANN model construction and training.
- Experiment 5 performs multiple model-training runs. It will take longer than the other experiments.
- Results can vary with software versions, hardware, and training conditions.
Author
Saqlain
License
No license has been specified for this repository. Unless a license is added, the default copyright rules apply; reuse and redistribution are not automatically granted.
