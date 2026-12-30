<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/kenzy-dark.gif">
  <source media="(prefers-color-scheme: light)" srcset="./images/kenzy-light.gif">
  <img src="./images/kenzy-light.gif" width="100%" alt="Kenzy Ahmed Fathy — AI and Machine Learning Engineer. A letter K branches into three moving signal paths.">
</picture>

[Email](mailto:kenzyahmedd027@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kenzy-ahmedd) · [GitHub](https://github.com/kenzyahmed0)

I'm **Kenzy Ahmed Fathy**, an **AI and Machine Learning Engineer** working on audio classification, computer vision and the data pipelines behind machine learning. I like digging into the mistakes a model makes, especially when a single score hides a pattern.

## [EchoMind](https://github.com/kenzyahmed0/environmental-sound-classification) · Environmental sound classification

**When does an idling engine sound like a jackhammer?**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/echomind-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./images/echomind-light.svg">
  <img src="./images/echomind-light.svg" width="100%" alt="Of 270 idling-engine test clips, the model classified 164 correctly, labeled 71 as jackhammers and assigned 35 to other classes.">
</picture>

Our model mistook **71 of 270** idling-engine clips for jackhammers. That accounted for **67% of the 106 errors** on idling engines and was the most frequent mix-up in the test set.

I contributed fixes and documented validation results on a five-person team. We compared four classifiers on 8,732 UrbanSound8K recordings across ten sound classes.

| Model | Validation macro F1 | Test macro F1 |
| :--- | ---: | ---: |
| **YAMNet + SVM · selected** | **0.8124** | **0.7615** |
| YAMNet + multilayer perceptron | 0.7882 | 0.7800 |
| CNN on log-mel spectrograms | 0.7234 | 0.7558 |
| MFCC + SVM | 0.6945 | 0.7057 |

We chose the SVM on validation performance. The multilayer perceptron scored higher on the **2,459 held-out clips**, but switching models after seeing those results would have turned the test set into another selection step.

[Training code](https://github.com/kenzyahmed0/environmental-sound-classification/blob/main/src/train.py) · [Validation scores](https://github.com/kenzyahmed0/environmental-sound-classification/blob/main/experiments/results/validation_comparison.csv) · [Test scores](https://github.com/kenzyahmed0/environmental-sound-classification/blob/main/experiments/results/test_results.csv) · [Confusion matrix](https://github.com/kenzyahmed0/environmental-sound-classification/blob/main/experiments/results/confusion_matrix.csv) · [Gradio demo code](https://github.com/kenzyahmed0/environmental-sound-classification/blob/main/demo/app.py)

## Selected work

### [Traffic Sign Recognition](https://github.com/kenzyahmed0/traffic-sign-recognition)

I built a **43-class CNN** in Keras and applied the same resizing and normalization to training images and webcam frames. OpenCV displays the predicted class ID over each frame.

[Training pipeline](https://github.com/kenzyahmed0/traffic-sign-recognition/blob/main/train.py) · [Webcam inference](https://github.com/kenzyahmed0/traffic-sign-recognition/blob/main/realtime.py)

### [Azure Retail Data Pipeline](https://github.com/kenzyahmed0/End-to-End-Azure-Data-Engineering-Project)

I co-developed a PySpark pipeline with my team that processed **1,040,200 sales** and **30,000 warranty claims**. We produced four Parquet summaries and checked for missing references across five datasets. All four checks returned zero unmatched records.

[Databricks notebook](https://github.com/kenzyahmed0/End-to-End-Azure-Data-Engineering-Project/blob/main/silver_data_layer_transformation%20%281%29.ipynb) · [Data quality checks](https://github.com/kenzyahmed0/End-to-End-Azure-Data-Engineering-Project#data-quality-checks)

### [AI Code Reviewer](https://github.com/kenzyahmed0/AI-Code-Reviewer)

I connected a Streamlit interface to a hosted language model through OpenRouter. It takes a Python, JavaScript or Java file and returns a summary, possible bugs, suggested improvements and revised code.

[Interface](https://github.com/kenzyahmed0/AI-Code-Reviewer/blob/main/app.py) · [Model integration](https://github.com/kenzyahmed0/AI-Code-Reviewer/blob/main/reviewer.py) · [Review format](https://github.com/kenzyahmed0/AI-Code-Reviewer/blob/main/prompts.py)

## Education and training

- **Pharos University** · B.Sc. in Computer Science and Artificial Intelligence, expected 2027
- **DEPI** · Data Engineering Track, completed
- **Arab Academy for Science, Technology and Maritime Transport** · 100 hours of advanced data science training, July–September 2025

[kenzyahmedd027@gmail.com](mailto:kenzyahmedd027@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kenzy-ahmedd) · [All repositories](https://github.com/kenzyahmed0?tab=repositories)
