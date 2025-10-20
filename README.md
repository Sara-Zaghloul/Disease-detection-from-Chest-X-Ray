Project Goal:


A Deep learning model that can classify chest X-ray images as either Normal or Pneumonia, helping demonstrate how AI can support medical diagnosis.



Dataset:


Chest X-Ray Images (Pneumonia) – Kaggle: https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia


5,863 total images across training, test, and validation folders


Two classes: NORMAL, PNEUMONIA



Project Steps:


*Data Exploration


1-Visualize sample X-ray images


2-Understand class distribution (imbalanced data is expected)


*Data Preprocessing


1-Resize images (224x224)


2-Normalize pixel values


3-Apply data augmentation to balance the dataset and prevent overfitting



*Model Building


1-Start with a basic CNN (Conv2D → MaxPooling → Dense layers)


2-Transfer Learning (RestNet)



*Evaluation


1-Accuracy, Precision, Recall, F1-score


2-Confusion matrix


3-Visualize training vs validation performance (loss & accuracy curves)