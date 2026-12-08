# Applied AI Solutions for Business and Technology<br>
**Samanth Koduru**<br>
CIS 5523 — Applied AI for Business | Fall 2026<br>

This portfolio brings together seven course projects in machine learning, from an end-to-end housing regression workflow to neural networks and SMS text classification. Each project connects model development with evaluation, interpretation, and a practical business question.<br>

## Reflection section<br>
Across these modules, I learned to approach machine learning as a sequence of decisions: define the task, prepare the data, establish a baseline, train and tune a model, and evaluate it on examples kept separate from training. The California Housing project introduced regression pipelines and cross-validation. The classification project showed why accuracy alone can be misleading: a model that always predicts the majority class can look successful while missing the cases that matter. Precision, recall, F1, ROC-AUC, and confusion matrices helped me explain those trade-offs more clearly.<br>

I developed skills in data preprocessing, feature scaling, train/validation/test separation, cross-validation, hyperparameter tuning, visualization, and communicating results. The SVM project demonstrated how scaling affects optimization and prediction quality. Decision trees made model complexity and overfitting visible, while ensemble voting showed how combining models can improve performance. PCA taught me to measure efficiency instead of assuming that fewer features always help: it accelerated SGD in my saved run but made Random Forest training slower. The ANN and NLP projects extended this workflow to learning curves, early stopping, text preprocessing, numerical text representations, and neural network evaluation.<br>

My strongest examples are the dimensionality-reduction comparison and the SMS classifier. The first required explaining a result that differed across algorithms; the second combined preprocessing, training, evaluation, visualization, and an interactive interface. Together, these projects prepare me to prototype real-world ML tasks, compare models against meaningful baselines, discuss the business costs of false positives and false negatives, and communicate limitations alongside results. They also make clear that an educational model needs further validation, monitoring, and operational work before deployment.<br>

## AI Statement<br>
I used OpenAI ChatGPT/Codex extensively to support these projects and assemble this portfolio. Its role included generating and revising substantial portions of code and written explanations, adapting textbook notebooks to assignment requirements, restoring imports, diagnosing dependency and API compatibility issues, preparing visualizations, and drafting reflections. AI assistance also included executing notebooks locally and checking saved outputs against the requested sections. In the NLP project, this support covered preprocessing, Bag-of-Words and TF-IDF representations, the Keras model, evaluation, the process flowchart, and the interactive classifier. This assistance was substantial, and the portfolio should be understood as AI-assisted coursework. Numerical results cited here come from saved model outputs or the original Project 1 report. I remain responsible for understanding the methods, reviewing generated code and prose, and ensuring that any work I submit accurately represents my understanding. Individual notebooks retain their specific AI disclosures and source acknowledgments.<br>

## Projects completed in this course:<br>

### Project 1 Chapter 1: Machine Learning Review<br>
[Word report](AI_For_Business/01_Machine_Learning_Review/CIS5523_Week1_Project_Koduru.docx) · [Supporting notebook](AI_For_Business/01_Machine_Learning_Review/02_end_to_end_machine_learning_project_executed.ipynb) · [Open in Colab](https://colab.research.google.com/github/Samkoduru/Samanth_Koduru_AI_For_Business_Portfolio/blob/main/AI_For_Business/01_Machine_Learning_Review/02_end_to_end_machine_learning_project_executed.ipynb)<br>
California Housing: data exploration, geographic visualization, preprocessing, regression, cross-validation, and search-based tuning. The report records a final held-out RMSE of **$41,536.21**. The artifact uses the Chapter 2 end-to-end example for the course's Project 1 machine learning review.<br>

### Project 2 Chapter 3: Classification<br>
[Project notebook](AI_For_Business/02_Classification/03_classification_Koduru_completed.ipynb) · [Open in Colab](https://colab.research.google.com/github/Samkoduru/Samanth_Koduru_AI_For_Business_Portfolio/blob/main/AI_For_Business/02_Classification/03_classification_Koduru_completed.ipynb)<br>
MNIST digit classification, majority-class baselines, precision/recall, F1, confusion matrices, and ROC-AUC. The digit-3 classifier achieved **97.55% accuracy**, **78.32% recall**, and **0.9805 ROC-AUC** on the held-out test set, illustrating why accuracy needs context.<br>

### Project 3 Chapter 5: Support Vector Machines<br>
[Project notebook](AI_For_Business/03_Support_Vector_Machines/Module_3_Project_3_Samanth_Koduru.ipynb) · [Open in Colab](https://colab.research.google.com/github/Samkoduru/Samanth_Koduru_AI_For_Business_Portfolio/blob/main/AI_For_Business/03_Support_Vector_Machines/Module_3_Project_3_Samanth_Koduru.ipynb)<br>
Wine classification with unscaled/scaled LinearSVC, an RBF kernel, and tuning of C and gamma. The tuned model correctly classified **44 of 45 test samples (97.78%)**; the notebook also visualizes predicted versus actual classes.<br>

### Project 4 Chapter 6: Decision Trees<br>
[Project notebook](AI_For_Business/04_Decision_Trees/06_decision_trees_module4.ipynb) · [Open in Colab](https://colab.research.google.com/github/Samkoduru/Samanth_Koduru_AI_For_Business_Portfolio/blob/main/AI_For_Business/04_Decision_Trees/06_decision_trees_module4.ipynb)<br>
Tree tuning, interpretability, overfitting, decision boundaries, and a manually constructed majority-vote ensemble. The single tree achieved **85.95%** test accuracy; voting across 1,000 small trees achieved **87.30%**.<br>

### Project 5 Chapter 8: Dimensionality Reduction<br>
[Project notebook](AI_For_Business/05_Dimensionality_Reduction/Module_5_Dimensionality_Reduction_Samanth_Koduru.ipynb) · [Open in Colab](https://colab.research.google.com/github/Samkoduru/Samanth_Koduru_AI_For_Business_Portfolio/blob/main/AI_For_Business/05_Dimensionality_Reduction/Module_5_Dimensionality_Reduction_Samanth_Koduru.ipynb)<br>
PCA retained 95% of variance in **154 of 784 features**, with t-SNE and other methods used for visualization. SGD classifier fit time improved **6.47×** and accuracy rose from **87.40% to 89.59%**. Random Forest became slower and less accurate after PCA. Timings are from one local run; the notebook also reports PCA overhead.<br>

### Project 6 Chapter 10: Artificial Neural Networks<br>
[Project notebook](AI_For_Business/06_Artificial_Neural_Networks/Module_6_ANN_Samanth_Koduru.ipynb) · [Open in Colab](https://colab.research.google.com/github/Samkoduru/Samanth_Koduru_AI_For_Business_Portfolio/blob/main/AI_For_Business/06_Artificial_Neural_Networks/Module_6_ANN_Samanth_Koduru.ipynb)<br>
An MNIST neural network built with Keras/TensorFlow, with learning-rate exploration, early stopping, checkpoint restoration, learning curves, and TensorBoard. The restored model achieved **97.85% test accuracy**; it remained below the source exercise's suggested 98% goal in this run.<br>

### Project 7 Chapter 16: Natural Language Processing<br>
[Project notebook](AI_For_Business/07_Natural_Language_Processing/Samanth_Koduru_Module_7_Project_7_NLP.ipynb) · [Open in Colab](https://colab.research.google.com/github/Samkoduru/Samanth_Koduru_AI_For_Business_Portfolio/blob/main/AI_For_Business/07_Natural_Language_Processing/Samanth_Koduru_Module_7_Project_7_NLP.ipynb)<br>
SMS ham/spam classification with text cleaning, tokenization, stemming, Bag-of-Words, TF-IDF, and a Keras neural network. Saved test results: **98.72% accuracy**, **99.13% spam precision**, **90.48% spam recall**, and **0.9461 spam F1**. Includes learning curves, a confusion matrix, a Graphviz workflow, and an interactive classifier.<br>

## Link to the Project Notebooks:<br>
[Link to Project on Google](https://drive.google.com/drive/folders/15jgc0tkyG9n-nwxs_XEHP9R-t8UtvQj_?usp=sharing)<br>
All seven projects are available in the [AI_For_Business collection](AI_For_Business).<br>

## Viewing and running the work<br>
Open the notebooks on GitHub to inspect saved outputs, or use each **Open in Colab** link to run a copy. If GitHub cannot render a large notebook, use its Colab link. Save a copy to your own Drive before editing. Packages and datasets may need internet access, and PCA/t-SNE/MDS runs can take several minutes. Interactive controls require a running notebook.<br>

Projects 2–7 contain **175 executed code cells in total**, with no saved error outputs. Project 1's supplementary notebook adds 80 executed code cells. These checks describe the recovered files and their saved local runs; this portfolio assembly did not retrain the models or verify execution in Google Colab. Results depend on the data split, runtime, and software versions, and scores across different tasks are not direct model comparisons.<br>

## Sources and acknowledgments<br>
Projects 1–6 adapt examples or exercises from Aurélien Géron's [Hands-On Machine Learning, third-edition notebooks](https://github.com/ageron/handson-ml3). The upstream [Apache 2.0 license](LICENSE) and [attribution notes](ATTRIBUTION.txt) are included. Project 7 uses the assigned [UCI SMS Spam dataset](https://huggingface.co/datasets/ucirvine/sms_spam); dataset use remains subject to its source terms. This repository distinguishes course adaptations and AI-assisted additions from the underlying reference material.<br>
