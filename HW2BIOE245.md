# UCSF BIOE245 Homework Report

## Task 1: Run Training
Training was run locally on CPU using bash train_and_eval.sh. 
The model trained for 38 epochs over approximately 6 hours, 
achieving a best validation AUC of 0.9997 at epoch 28.
The TA’s full 100-epoch output was also used for 
analysis in the following tasks.

## Task 2: Training Configuration Analysis

### Question 1: Learning Rates
The starting learning rate is -> 0.001 in the code
At epoch = 50: multiplied by gamma (0.1) -> becomes 0.0001
At epoch = 75: multiplied by gamma (0.1) again -> becomes 0.00001

### Question 2: Train/Val/Test Split
- Training Set: 89,996 samples
- Validation Set: 10,004 samples
- Test Set: 7,180 samples

### Question 3: Model Input Dimensions
The input dimensions per batch are [128, 3, 28, 28]:
- 128 = batch size
- 3 = RGB channels
- 28 x 28 = image height and width

### Question 4: Model Output Dimensions
The output dimensions during training are [128, 9]:
- 128 = batch size
- 9 = number of tissue classes (including adipose, background, debris, 
lymphocytes, mucus, smooth muscle, normal colon mucosa, 
cancer-associated stroma, colorectal adenocarcinoma epithelium)

These values represent the raw logit scores for each class. 
The highest scoring class is the model's predicted tissue type.

### Question 5: Task Type and Loss Function
This is a multi-class classification task with 9 tissue categories.
The loss function used is CrossEntropyLoss,
which is standard for multi-class classification problems where
each image belongs to exactly one class.

### Question 6: Generated Files
After training, 6 files are generated inside the output directory 
(PathMNIST_ResNet18/pathmnist/[timestamp]/):

1. best_model.pth (44.8 MB) - The saved weights of the best model 
   based on highest validation AUC during training

2. pathmnist_log.txt - A text log with the final train/val/test 
   AUC and accuracy scores

3. pathmnist_train_[AUC]1.000_[ACC]1.000@model1.csv - Prediction 
   scores for every training sample

4. pathmnist_val_[AUC]1.000_[ACC]0.988@model1.csv - Prediction 
   scores for every validation sample

5. pathmnist_test_[AUC]0.984_[ACC]0.889@model1.csv - Prediction 
   scores for every test sample

6. Tensorboard_Results/ - Folder containing the TensorBoard events 
   file with training curves (loss, AUC, accuracy per epoch)

## Task 3: Training Statistics Visualization

### Question 1: Where are training statistics stored?
The training statistics are stored in the TensorBoard events file 
inside the Tensorboard_Results/ folder. They can be visualized 
using Python's tensorboard and matplotlib libraries. Additionally, the 
statistics can also be visualized here using Python's tensorboard 
and matplotlib libraries, as demonstrated by the training curves plot. 

### Question 2: How many curves are displayed?
There are 9 curves total across 3 plots:
- Loss (train, val, test): average cross-entropy loss per epoch
- AUC (train, val, test): Area Under the ROC Curve per epoch
- Accuracy (train, val, test): fraction of correctly classified 
  samples per epoch

### Question 3: Learning rate schedule correlation
The learning rate drops at epoch 50 and epoch 75. Looking at the 
curves, the train/val loss decreases further and AUC/accuracy 
stabilize after these milestones, as the smaller learning rate 
allows finer weight adjustments.

![Training Curves](training_curves.png)

### Question 4: Curve trend observations
- Train loss: steadily decreasing, approaching 0 (model fits 
  training data very well)
- Val loss: decreases then stabilizes around 0.1
- Test loss: fluctuates significantly throughout training
- Train/Val AUC and accuracy: increase rapidly and plateau near 
  1.0, showing the model learns well
- Test AUC/accuracy: fluctuates more than train/val, stabilizing 
  around 0.984 AUC and 0.889 accuracy, indicating some 
  generalization gap to unseen data from a different clinical center

## Task 4: AUC Metric Analysis

### Question 1: Is AUC used in this training script?
Yes, AUC is used. Since this is a multi-class problem (9 classes), 
AUC is adapted using a one-vs-rest approach — each class is 
treated as a binary classification problem against all other 
classes, and the AUC scores are averaged across all 9 classes.

### Question 2: What curve does AUC refer to?
AUC refers to the Area Under the ROC (Receiver Operating 
Characteristic) curve. The ROC curve plots True Positive Rate 
vs False Positive Rate at different classification thresholds.
One ROC curve is plotted per class using a one-vs-rest approach 
in this 9-class problem.

![ROC Curves](roc_curve.png)

The per-class AUC scores on the test set are:
- Adipose: 0.997
- Background: 0.992
- Debris: 0.962
- Lymphocytes: 1.000
- Mucus: 0.995
- Smooth muscle: 0.955
- Normal colon mucosa: 0.998
- Cancer-assoc. stroma: 0.960
- Adenocarcinoma: 0.997

### Question 3: Correct and Incorrect Predictions for 5 Classes

![Class Examples](class_examples.png)

- **Adipose**: Correctly predicted as adipose. 
     Incorrectly predicted as smooth muscle (similar fibrous texture).
- **Debris**: Correctly predicted as debris. 
     Incorrectly predicted as smooth muscle (similar color/texture).
- **Lymphocytes**: Correctly predicted as lymphocytes. 
     Incorrectly predicted as debris (similar dark purple pattern).
- **Mucus**: Correctly predicted as mucus. 
     Incorrectly predicted as cancer-assoc. stroma (similar pink tones).
- **Smooth muscle**: Correctly predicted as smooth muscle. 
     Incorrectly predicted as debris (similar texture).

## Task 5: Bonus - DermaMNIST Classification

To adapt the code for DermaMNIST, two changes were needed 
in train_and_eval.sh:

1. Changed --data_flag from pathmnist to dermamnist
2. Changed DATASET_ROOT and OUTPUT_ROOT to DermaMNIST folders

The script automatically handles the differences between datasets
(different number of classes, channels, etc.) because it reads 
dataset metadata from the MedMNIST INFO dictionary.

After 1 epoch of training on CPU, the model achieved an AUC of 
0.876 on DermaMNIST, demonstrating the code generalizes 
successfully to a new dataset.
