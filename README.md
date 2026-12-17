# MLNN-Diabetes-Prediction-ChatGPT-vs-Claude
MLNN: Diabetes Prediction — ChatGPT vs Claude
This project compares two independently generated machine-learning workflows for binary diabetes prediction using Random Forest and XGBoost. It evaluates ChatGPT and Claude in data preparation, exploratory data analysis (EDA), model implementation, hyperparameter tuning, predictive performance and reproducibility.

Author: Sai Pavan Garine
Module: MSc Machine Learning and Neural Networks (MLNN)
Coursework: December 2026
Repository contents
File	Description
ChatGPT_Implementation.ipynb	ChatGPT-generated workflow, including saved execution results.
MLNN_Claude_Assignment_pynb.ipynb	Claude-generated workflow for data preparation, EDA, training and evaluation.
MLNN_assignment_data_2026A.xlsx	Original coursework dataset required by both notebooks; obtain the authorised copy if it is not included here.
README.md	Project description and reproducibility instructions.
Dataset
The supplied Excel workbook contains 776 observations, eight predictors and one binary target, Outcome (0 = negative, 1 = positive).

The predictors are Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction and Age.

The source contains missing values, inconsistent numeric formats, non-numeric outcome labels, implausible measurements and duplicated records. Each implementation performs its own preprocessing so that the strengths and weaknesses of the generated workflows can be compared.
How to run
Option 1: Google Colab (recommended)
1. Download the repository notebooks, or open them from the repository in Google Colab.
2. Obtain the original file MLNN_assignment_data_2026A.xlsx. Keep the filename unchanged.
3. Open ChatGPT_Implementation.ipynb and select Runtime → Run all. Upload the workbook when the notebook requests it.
4. Open MLNN_Claude_Assignment_pynb.ipynb in a separate Colab session. Upload the workbook to the session or when prompted, and run all cells from top to bottom.
5. Allow the hyperparameter searches to finish. Claude performs a larger search and additional analyses, so it may take longer.
6. Review the generated plots, metrics and exported results.
A standard CPU runtime is sufficient for these tree-based models.
Option 2: Local Jupyter Notebook
Use Python 3 with Jupyter and install the dependencies:
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn xgboost openpyxl scipy joblib
Place the original Excel file in the same working directory as the notebooks, start Jupyter with jupyter notebook, and run each notebook in a separate kernel from top to bottom. If necessary, adjust the dataset path in the loading cell. The ChatGPT notebook includes a Colab-oriented package installation cell and falls back to the local Excel filename outside Colab.
Experimental methodology
Both workflows use stratified 80:20 and 70:30 train-test splits, random seed 42, and five-fold stratified cross-validation for randomized hyperparameter search. Median imputation is fitted within the model pipelines using training data only.
Setting	ChatGPT	Claude
Records retained for modelling	551	768
Hyperparameter candidates per model/split	8	40
CV objective	Positive-class F1	ROC-AUC
Models	Random Forest, XGBoost	Random Forest, XGBoost
Evaluation metrics
Accuracy, precision, recall, positive-class F1 and ROC-AUC are reported. Recall and F1 are especially useful for examining missed positive cases and the precision-recall trade-off. ROC-AUC measures discrimination across classification thresholds.
Recorded held-out test results
GenAI tool	Model	Train:test	Accuracy	Precision	Recall	F1	ROC-AUC
ChatGPT	Random Forest	80:20	0.7658	0.6275	0.8205	0.7111	0.8155
ChatGPT	XGBoost	80:20	0.7748	0.6458	0.7949	0.7126	0.8045
ChatGPT	Random Forest	70:30	0.7711	0.6282	0.8448	0.7206	0.8541
ChatGPT	XGBoost	70:30	0.7530	0.6076	0.8276	0.7007	0.8226
Claude	Random Forest	80:20	0.7338	0.5915	0.7778	0.6720	0.8109
Claude	XGBoost	80:20	0.7403	0.6842	0.4815	0.5652	0.8022
Claude	Random Forest	70:30	0.7532	0.6304	0.7160	0.6705	0.8325
Claude	XGBoost	70:30	0.7403	0.6615	0.5309	0.5890	0.8235
The table records the original experimental results used in the report. Exact results can vary with package versions.
Generated outputs
Running the notebooks produces labelled EDA plots, confusion matrices, ROC curves, model comparison tables and feature-importance figures.
- ChatGPT: chatgpt_outputs/, including eda/, model_plots/ and chatgpt_model_comparison_results.csv.
- Claude: task1_outputs/ and task2_3_outputs/, with exported plots, tables and ZIP archives.
Critical comparison and limitations
Claude retained 768 of the 776 original observations and handled inconsistent numerical and outcome formats more successfully. ChatGPT's final implementation converted valid text outcome labels to missing values, losing 220 valid labels before removing five duplicates. Claude also provided more extensive EDA, tuning and uncertainty analysis.

ChatGPT's Random Forest with the 70:30 split achieved the highest observed F1 (0.7206) and ROC-AUC (0.8541). However, differences in retained records, held-out test populations, tuning objectives and search sizes make the two GenAI workflows unsuitable for a strictly controlled predictive-performance comparison. Higher observed metrics do not establish that one GenAI or model generalises better.

The original workflows are retained for comparison rather than silently correcting their shortcomings. A fair follow-up should use shared, validated preprocessing, identical test records and matched tuning budgets. These models are experimental and are not intended for clinical diagnosis.
GenAI disclosure
ChatGPT and Claude assisted with code generation, workflow development and analysis. ChatGPT also assisted with the report revision. The coursework report discusses the tools' strengths, errors and limitations. Prompt evidence is submitted separately.
