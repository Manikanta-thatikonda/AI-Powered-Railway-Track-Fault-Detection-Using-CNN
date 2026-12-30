# AI-Powered-Railway-Track-Fault-Detection-Using-CNN

## About the Project

This project focuses on identifying railway track defects using Deep Learning and Computer Vision. It uses railway track images to classify whether a track is defective or non-defective.

The main goal of this project is to build a Convolutional Neural Network (CNN) model that can automatically analyse railway track images and identify possible defects.

By using image classification, this project demonstrates how AI can support railway track inspection and help identify areas that may require further investigation and maintenance.

## Dataset

The dataset contains 383 railway track images divided into three folders: Training, Validation and Testing.

The images are classified into two categories:

- **Defective:** Images showing railway track defects.
- **Non-defective:** Images showing railway tracks without visible defects.

### Dataset Distribution

| Dataset | Defective | Non-defective | Total |
|---|---:|---:|---:|
| Training | 149 | 150 | 299 |
| Validation | 31 | 31 | 62 |
| Testing | 11 | 11 | 22 |
| **Total** | **191** | **192** | **383** |

## Analysis

I used Python to load, prepare and analyse railway track images for Deep Learning.

First, I imported the required libraries, including TensorFlow, Keras, OpenCV, NumPy, Matplotlib and Seaborn.

I loaded the images from the training, validation and testing folders and resized all images to 120 × 120 pixels so that they had the same dimensions.

I assigned numerical labels to the images:

- 0 – Defective
- 1 – Non-defective

After converting the images into NumPy arrays, I normalized the pixel values by dividing them by 255. This converted pixel values into a range between 0 and 1.

Next, I built a Convolutional Neural Network (CNN) using three convolutional layers, Max Pooling layers, Flatten, Dense layers and Dropout.

I compiled the model using the Adam optimizer, Sparse Categorical Crossentropy loss function and accuracy as the evaluation metric.

I trained the model for 15 epochs with a batch size of 16 and used validation data to monitor its performance.

Finally, I evaluated the model using test data, a classification report and a confusion matrix. I also tested individual railway track images and saved the trained model in Keras format.

## Skills Used

Python, NumPy, Pandas, OpenCV, TensorFlow, Keras, Matplotlib, Seaborn, Deep Learning, Computer Vision, Image Processing, Image Classification, Convolutional Neural Networks (CNN), Max Pooling, Dropout, Model Training, Model Evaluation, Confusion Matrix and Classification Report.

## Key Insights & Outcomes

After training and testing the CNN model, I obtained the following results:

- **Training:** The model was trained using 299 railway track images.
- **Validation:** Used 62 images to monitor the model during training.
- **Testing:** Evaluated the model using 22 unseen images.
- **Test Accuracy:** The model achieved approximately 68.18% accuracy on the test dataset.
- **Defective Classification:** Achieved 70% precision and 64% recall.
- **Non-defective Classification:** Achieved 67% precision and 73% recall.

I also tested individual railway track images to check whether the model could correctly classify them as defective or non-defective.

## Outcome

This project gave me practical experience in building a Deep Learning model for image classification using CNN.

I learned how to load and preprocess image datasets, resize images, normalize pixel values, build CNN layers, train a model and evaluate its performance using different evaluation techniques.

I also understood how Computer Vision and Deep Learning can be applied to practical railway inspection problems.

Overall, this project helped me improve my understanding of image processing, CNN architecture and real-world applications of AI.

**Tools:** Python | Jupyter Notebook | TensorFlow | Keras | OpenCV | NumPy | Matplotlib | Seaborn | Scikit-learn

## Project Files

- `Railway_dataset.zip` – Railway track image dataset.
- `Railway_Track_Fault_Detection_CNN_Step_by_Step.ipynb` – Complete step-by-step implementation of the CNN model.
- `railway_track_fault_detection_cnn.keras` – Saved trained CNN model.

