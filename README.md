# Applied AI Solutions for Business and Technology<br>
**Prasanna Kumar Kodali**<br>
**CIS 5523 | Applied AI for Business Portfolio**<br>
[GitHub Profile](https://github.com/kodaliprasannakumar) · [Project Collection on Google Drive](https://drive.google.com/drive/folders/1wo6Ya79urkZ9KdatqQj9wsFKKPCmK6QE)<br>

This portfolio brings together seven course projects covering machine learning foundations, classification, support vector machines, decision trees, dimensionality reduction, artificial neural networks, and natural language processing. The projects demonstrate how I prepare data, compare models, interpret evaluation results, and connect technical findings to business decisions.<br>

## Reflection<br>
### What I learned across the modules<br>
My learning progressed from reviewing the machine learning workflow to building and evaluating models for numerical, image, and text data. The early projects helped me understand why a clear prediction target, suitable training and test sets, and a meaningful baseline matter. Classification taught me that high accuracy can hide weaknesses when one class is much more common than another. Precision, recall, F1-score, confusion matrices, and ROC curves helped me examine different kinds of errors.<br>

The SVM project showed me how feature scaling affects convergence and why a preprocessing pipeline belongs inside cross-validation. Decision trees helped me connect model complexity with overfitting and understand how regularization and majority voting affect generalization. Dimensionality reduction taught me to measure trade-offs: retaining most of the variance does not guarantee better accuracy or faster training for every model. The ANN and NLP projects extended this foundation to neural-network training, validation-based checkpoint selection, and converting raw text into numerical features.<br>

### Skills I developed<br>
- **Data preparation:** train/validation/test splitting, feature scaling, image normalization, text cleaning, tokenization, stopword removal, stemming, and TF-IDF.<br>
- **Model development:** classification baselines, linear and kernel SVMs, decision trees, tree ensembles, and feedforward neural networks.<br>
- **Model selection:** cross-validation, grid and randomized search, learning-rate experiments, early stopping, and checkpointing.<br>
- **Evaluation and communication:** accuracy, precision, recall, F1-score, ROC-AUC, RMSE, learning curves, confusion matrices, and clear notebook explanations.<br>
- **Tools:** Python, NumPy, pandas, Matplotlib, scikit-learn, TensorFlow/Keras, Google Colab, and GitHub.<br>

### Preparation for real-world ML tasks<br>
These projects prepared me to translate a business question into a modeling task, establish a baseline, choose evaluation measures that reflect the cost of mistakes, and communicate limitations alongside results. For example, a spam filter must balance missed spam against legitimate messages incorrectly blocked. A model with a strong classroom score still needs testing on representative operational data, monitoring, and appropriate privacy safeguards before deployment. I now approach model selection as a comparison of predictive performance, interpretability, computational cost, and the needs of the people using the results.<br>

## Selected Project Highlights<br>
- **NLP — SMS spam classification:** The saved test output reports **98.53% accuracy**, **99.1% spam precision**, and **88.9% spam recall**. Examining the errors revealed one legitimate message flagged as spam and 14 spam messages missed, making the precision–recall trade-off concrete.<br>
- **Dimensionality reduction — MNIST:** PCA changed SGD test accuracy from **87.40% to 89.59%**, while Random Forest accuracy changed from **97.05% to 94.88%**. This comparison strengthened my understanding that preprocessing must be evaluated with the model that uses it.<br>
- **ANN — handwritten-digit recognition:** A feedforward Keras network achieved **98.17% test accuracy** in the saved run, using validation loss for checkpoint selection.<br>

These are results recorded in the linked course notebooks, not production benchmarks. Different datasets and splits make the projects' accuracy figures unsuitable for direct comparison, and rerunning may produce different results.<br>

## AI Statement<br>
I used generative AI, including ChatGPT and Google Colab's Gemini, to support these projects. Assistance included explaining unfamiliar concepts, drafting and revising portions of Python code and written explanations, troubleshooting errors and convergence warnings, and developing visualizations and notebook structure. The extent of assistance varied by project and included substantial code drafting in some notebooks. I used notebook execution, displayed outputs, course materials, and documentation to assess the work and develop my understanding. Generative AI also helped organize this portfolio and draft this reflection. I remain responsible for reviewing the submitted content, explaining the methods and results, and following the course's academic-integrity requirements.<br>

## Projects Completed in This Course<br>
1. **Project 1 Chapter 1: Machine Learning Review** — [Word Document](https://drive.google.com/file/d/1AWQpMPpkTabg6gF2ICSQv55TazkY_yWj/view). Review of the ML workflow, with California housing visualizations, regression evaluation, cross-validation, and hyperparameter-search evidence. The original report includes the Chapter 2 end-to-end housing exercise.<br>
2. **Project 2 Chapter 3: Classification** — [Open Notebook](https://colab.research.google.com/drive/1DlCrnAknK-zJcF57IZf40iBRtGR5Uqkn). MNIST binary classification, cross-validation, confusion matrices, precision–recall trade-offs, and ROC analysis.<br>
3. **Project 3 Chapter 5: Support Vector Machines** — [Open Notebook](https://colab.research.google.com/drive/1DGR8WcBFsxu2RpNiEXHYX-7vHS12ei9V). Wine classification with linear and RBF-kernel SVMs, feature scaling, and randomized hyperparameter search.<br>
4. **Project 4 Chapter 6: Decision Trees** — [Open Notebook](https://colab.research.google.com/drive/1T31tYlyEF72Uyrg3Fb9z95Wk5AACu3EK). Classification of the moons dataset, tree tuning, decision-boundary visualization, and a majority-vote ensemble.<br>
5. **Project 5 Chapter 8: Dimensionality Reduction** — [Open Notebook](https://colab.research.google.com/drive/1Edw1l64rv4C9Ltgab3SJeON1aulP8KtU). PCA comparisons on MNIST and t-SNE visualizations of handwritten digits.<br>
6. **Project 6 Chapter 10: Artificial Neural Networks** — [Open Notebook](https://colab.research.google.com/drive/1jF4aJRHzMFZ1SG3TbMxLs1Yw2mPNeNVu). A Keras multilayer perceptron for MNIST, learning-rate exploration, early stopping, checkpoints, and learning curves.<br>
7. **Project 7 Chapter 16: Natural Language Processing** — [Open Notebook](https://colab.research.google.com/drive/1dJYLsaMHmevnvocMD8L3sGciXqauB-Pc). SMS spam classification using text preprocessing, Bag-of-Words/TF-IDF features, a Keras classifier, and an interactive prediction interface.<br>

## Link to the Project Notebooks<br>
[Link to Project on Google — AI_For_Business](https://drive.google.com/drive/folders/1wo6Ya79urkZ9KdatqQj9wsFKKPCmK6QE)<br>
The folder contains the Project 1 Word report and the six notebooks for Projects 2–7. Open a notebook in Google Colab to inspect its saved results. To run it, save your own copy and execute the cells in order; dependencies and dataset-loading steps are included in the notebooks.<br>

## Acknowledgments<br>
Several notebooks adapt course-assigned exercises and starter material from Aurélien Géron's [Hands-On Machine Learning, Third Edition](https://github.com/ageron/handson-ml3). Their original attribution is retained. This portfolio presents coursework and learning exercises; it does not claim that textbook starter code or public datasets are original creations.<br>
