# Hand-Gesture-Recognition-Using-Machine-Learning
Developed a hand gesture recognition model using the LeapGestRecog dataset to classify 10 different gestures from grayscale images. Implemented SVM and PCA for feature extraction and classification. The system can be used for gesture-based control in HCI, robotics, and smart environments.
This project implements a hand gesture recognition system using image data to classify different hand gestures. The goal is to enable intuitive human-computer interaction through gesture-based control.
We use the [LeapGestRecog dataset](https://www.kaggle.com/datasets/gti-upm/leapgestrecog), which contains over 20,000 images of hand gestures captured using a Leap Motion sensor. Each gesture corresponds to a different class label and can be used for gesture control systems in real-world applications.

---

## 🎯 Objective

To develop a machine learning model that can:
- Recognize and classify various hand gestures from images
- Enable gesture-based user interfaces for applications such as virtual reality, robotics, and smart home systems

---

## 📁 Dataset

- **Source**: [LeapGestRecog | Kaggle](https://www.kaggle.com/datasets/gti-upm/leapgestrecog)
- **Description**: Contains 10 gesture classes from 10 subjects, with over 20,000 grayscale images in total
- **Resolution**: 320x240 pixels
- **Format**: PNG images, organized into folders by subject and gesture type

---

## ⚙️ Workflow

1. **Data Preprocessing**
   - Load and resize images
   - Convert to grayscale and normalize
   - Encode labels

2. **Feature Extraction**
   - Flatten raw pixel data or extract features using PCA/HOG

3. **Model Training**
   - Train using classification algorithms like:
     - Support Vector Machine (SVM)
     - K-Nearest Neighbors (KNN)
     - Random Forest
   - Evaluate using accuracy, confusion matrix, precision, recall

4. **Visualization**
   - Display sample predictions
   - Plot confusion matrix and learning curves

---

## 🛠️ Tools & Technologies

- Python  
- NumPy, Pandas  
- OpenCV, scikit-learn  
- Matplotlib, Seaborn  
- Jupyter Notebook

---

## 📊 Results

- Achieved high accuracy in classifying gestures using SVM and PCA  
- Demonstrated real-time prediction capability (optional)  
- Proved feasibility of ML-based gesture control systems

---

## ✅ Future Work

- Implement real-time recognition using webcam or Leap Motion input  
- Integrate with applications (e.g., robot control, smart home)  
- Use deep learning (CNN) for improved accuracy and automation

---

## 📁 Project Structure


