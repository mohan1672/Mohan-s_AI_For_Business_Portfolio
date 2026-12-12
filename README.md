# **Applied AI Solutions for Business and Technology**<br>

**Name:** Mohan Vamsi Seelam<br>
**University:** Southwest Baptist University<br>
**Course:** CIS 5523 – Applied AI Solutions for Business and Technology<br>

## Overview<br>

This repository is my learning portfolio from the graduate course *Applied AI: Solutions for Business and Technology*. It collects seven hands-on projects that follow the textbook *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow* (3rd ed., Aurélien Géron). Each project runs in Google Colab and covers one area of machine learning, from a review of core concepts through natural language processing. The goal of the portfolio is to show not only the final models but also how I chose methods, checked results, and explained what the numbers meant.<br>

## Reflection<br>

**What I learned across all modules:** This course took me through the complete machine learning workflow: loading and visualizing data, preprocessing it, training models, comparing them with metrics, and tuning hyperparameters. The most useful lesson was that a single number rarely settles a question. A model can look strong on one measure and still be the wrong choice, so every result needs context.<br>

Several projects made this concrete. In the California housing project (Chapter 2), I compared RMSE across Linear Regression, Decision Tree, and Random Forest models, and the first model I tried was not the one I would trust most. I then used GridSearchCV and RandomizedSearchCV to tune the forest model and compared the search results, which taught me that tuning is only useful when it is measured carefully. In the MNIST project (Chapter 3), a digit-5 classifier scored about 90% cross-validation accuracy, but that figure was misleading on imbalanced data. Precision, recall, and F1 told a more honest story, and the ROC-AUC of about 0.96 on the digit-3 classifier showed how well it separated the two classes across thresholds.<br>

The natural language processing project (Chapter 16) showed me how raw text becomes model input. I cleaned messages, tokenized them, and converted them to Bag-of-Words features, then built a Keras network with an embedding layer and a sigmoid output to separate spam from legitimate messages. Training with a validation split and reading the accuracy and loss curves helped me recognize when a model was learning useful patterns and when it was starting to overfit.<br>

The remaining projects extended the same workflow to other model families. The Chapter 1 review set out the vocabulary and the train/test discipline that every later project relies on. The support vector machine and decision tree projects showed how different classifiers draw boundaries in the data and how their settings change those boundaries. The dimensionality reduction project showed that simplifying a dataset can make models easier to train and interpret, and the neural network project showed how layers and training choices affect performance.<br>

**Skills I developed:**<br>
- **Exploratory data analysis and visualization:** scatter plots of median income against house value, geographic plots of housing prices over a California map, and inspecting the first rows of a text dataset before modeling<br>
- **Model evaluation:** RMSE, cross-validation, confusion matrices, precision, recall, F1, ROC-AUC, and classification reports, and choosing among them based on the problem<br>
- **Hyperparameter tuning:** GridSearchCV and RandomizedSearchCV, comparing best scores, and recording fitting time to weigh accuracy against cost<br>
- **Text preprocessing and feature extraction:** lowercasing, punctuation and stopword removal, tokenization, train/test splitting, and CountVectorizer<br>
- **Neural networks with Keras:** building Sequential models, choosing loss functions and optimizers, using validation splits, and reading training and validation curves<br>
- **Reproducible documentation:** recording the outputs, timings, and tables that show a notebook was run, so the results can be checked<br>

**How these projects prepare me for real-world ML tasks:** The same methods apply directly to business problems. Customer segmentation can use the clustering and dimensionality reduction methods. Fraud detection and churn prediction can use the classification and evaluation methods, where precision and recall matter more than raw accuracy. Demand forecasting can use the regression and tuning methods. Automated document processing and support ticket routing can use the text preprocessing and neural network methods. Beyond the techniques, the most important habits are comparing against a simple baseline, checking metrics that match the business cost of errors, and tuning with cross-validation rather than a single lucky split. These projects also prepare me for graduate research, where I expect to work with high-dimensional data, simplify it before modeling, and report results carefully enough to defend them.<br>

## AI Statement<br>

I used Claude, an AI assistant made by Anthropic, during this course, and I want to describe that use accurately. I used it in four main ways. First, to explain notebook sections and identify where each required output appears in the Colab workflow, which helped me understand the purpose of each cell instead of only running it. Second, to help debug errors. For example, a training label was stored as text instead of integers, which caused a digit-3 classifier to fail until the labels were cast correctly, and I worked through that fix together with the assistant. Third, to generate starter code for some exercises, which I then ran, read line by line, and modified where needed. Fourth, to draft and tighten writeup text, such as introductions, the reflection structure, and discussion-board posts, which I revised so the wording reflects my own understanding.<br>

I ran every notebook myself in Google Colab, checked the outputs against what the code should produce, and confirmed the numbers I report. I edited any AI-drafted code or text that did not match the work I actually did, and I am responsible for the final submissions. I can explain the reasoning behind each model, metric, and conclusion in them.<br>

## Projects Completed in This Course<br>

- Project 1 Chapter 1: Machine Learning Review<br>
- Project 2 Chapter 3: Classification<br>
- Project 3 Chapter 5: Support Vector Machines<br>
- Project 4 Chapter 6: Decision Trees<br>
- Project 5 Chapter 8: Dimensionality Reduction<br>
- Project 6 Chapter 10: Artificial Neural Networks<br>
- Project 7 Chapter 16: Natural Language Processing<br>

## Link to the Project Notebooks<br>
All seven completed projects, including the assignment documentation and Google Colab notebooks, are organized in my Google Drive portfolio folder<br>
- [Link to Project on Google Drive](https://drive.google.com/drive/folders/1mwR2OL7_YAybvYgi8A4Ohy036tLMiTNe?usp=sharing)<br>
