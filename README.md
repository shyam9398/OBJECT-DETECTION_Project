# Object Detection Project

## Overview

This project implements an **Object Detection System** using **Artificial Intelligence (AI), Deep Learning, and Computer Vision** techniques. The system is designed to detect objects present in images and identify them with labels using **COCO dataset object classes**. The model predicts the object location by generating a **bounding box** around the detected object and displays the object label with a confidence score.

The project demonstrates how machine learning models can analyze images, identify objects, and visually represent detections using bounding boxes. It is trained using a subset of the **COCO (Common Objects in Context) Dataset**, which contains various real-world object categories.

---

## Project Objective

The primary objectives of this project are:

* To build an AI-based Object Detection System.
* To detect objects from images using Deep Learning.
* To predict bounding box coordinates around detected objects.
* To identify objects using COCO labels.
* To visualize detection results using OpenCV and Matplotlib.

---

## Features

* Detects objects from images.
* Displays object labels.
* Generates bounding boxes around detected objects.
* Shows prediction confidence score.
* Uses COCO dataset labels for object identification.
* Deep learning-based implementation.

---

## Technologies Used

This project is implemented using the following technologies:

* **Python**
* **TensorFlow / Keras**
* **OpenCV**
* **NumPy**
* **Matplotlib**
* **Scikit-Learn**
* **Jupyter Notebook / VS Code**

---

## Dataset Information

This project uses the **COCO Dataset (Common Objects in Context)** for object detection training and testing.

### About COCO Dataset

COCO is one of the most widely used datasets in computer vision for:

* Object Detection
* Image Segmentation
* Object Recognition
* Image Captioning

The dataset contains thousands of images with multiple object annotations and labels.

### Object Categories in COCO Dataset

The dataset includes multiple object classes such as:

* Person
* Bicycle
* Car
* Motorcycle
* Bus
* Train
* Dog
* Cat
* Horse
* Zebra
* Bird
* Laptop
* Mobile Phone
* Bottle
* Chair
* Traffic Light
* Stop Sign
* Bench
* Backpack
* And many more objects

### Dataset Link

**COCO Dataset:**
https://www.kaggle.com/datasets/ml20yq2/coco-dataset

### Dataset Structure

The dataset used in this project contains:

```text
dataset/
│── annotations_trainval2017/
│── coco_subset_images/
│── train/
│── test/
│── valid/
│── coco_subset_meta.csv
```

Since the original COCO dataset is very large, a **subset of images** was used for model training and testing.

---

## Project Workflow

### Step 1: Dataset Collection

The COCO dataset was downloaded from Kaggle and organized into train, test, and validation folders.

---

### Step 2: Data Preprocessing

Before training, the images were preprocessed.

Preprocessing steps include:

* Image resizing (**224 × 224**)
* Image normalization
* Bounding box extraction
* Image conversion into NumPy arrays

The preprocessing stage ensures that all images have a fixed input size suitable for training.

---

### Step 3: Dataset Splitting

The dataset was divided into:

* **Training Data – 70%**
* **Testing Data – 30%**

Using:

```python
train_test_split(test_size=0.3)
```

This helps the model learn effectively while evaluating performance on unseen data.

---

### Step 4: Model Building

A **Convolutional Neural Network (CNN)** model was developed using:

* Convolution Layers
* Max Pooling Layers
* Flatten Layer
* Dense Layers

The model predicts bounding box coordinates in the following format:

```text
[x1, y1, x2, y2]
```

Where:

* **x1, y1** → Starting coordinates
* **x2, y2** → Ending coordinates

These coordinates represent the object region in an image.

---

### Step 5: Model Training

The model was trained using:

* **Epochs:** 10
* **Batch Size:** 32
* **Validation Data:** Testing dataset

The training process helps improve prediction accuracy and bounding box localization.

---

### Step 6: Object Detection

After training, the model predicts:

* Object Label
* Bounding Box
* Confidence Score

Using **OpenCV**, the detected object is highlighted with a bounding rectangle.

---

## Output Example

The trained model successfully detects objects and identifies them using COCO labels.

### Example Detection Result

**Detected Object:** Stop Sign
**Confidence Score:** 0.89

The system detects the stop sign from the input image and generates a bounding box around it.

### Output Screenshot

![Object Detection Output](Screenshot%202026-05-28%20235623.png)

### Result Explanation

The output image above shows successful object detection using the trained model. The system identified the **stop sign** object and highlighted it using a bounding box while displaying the object label and confidence score.

This demonstrates the effectiveness of the object detection model in identifying real-world objects from images.

---

## Model Performance

The trained model successfully predicts object regions and displays detected objects using bounding boxes. The prediction accuracy improves with training epochs and proper dataset preprocessing.

---

## Project Files

```text
OBJ_DETECTION/
│── obj-detection.ipynb
│── README.md
│── .gitignore
│── yolov8n.pt
│── object_detection_model.h5
│── dataset/
│── Project_Report.pdf
```

---

## Future Enhancements

The project can be improved further by:

* Real-time webcam object detection
* Multi-object detection
* Higher accuracy models
* YOLO-based advanced detection
* Web or mobile application deployment

---

## GitHub Repository

Complete source code and project implementation files are available in this GitHub repository.

Repository Link:
https://github.com/mohan2515/git-commit--m-My-Object-Detection-Project-

---

## Author Details

**Name:** Bankuru Mohan Charan Teja
**College:** Sir C R Reddy College of Engineering
**Department:** Computer Science and Engineering (Final Year B.Tech)

---

## Conclusion

This project successfully demonstrates an **AI-based Object Detection System** using Deep Learning and Computer Vision techniques. The model is capable of detecting objects, predicting labels using COCO categories, and generating bounding boxes around detected objects.

The project provides practical knowledge of AI, image processing, and deep learning-based object detection systems.
