# **🧠 Real-Time Object Detection with OpenCV & SSD MobileNet v3**

This project demonstrates real-time object detection using OpenCV’s DNN module and a pre-trained SSD MobileNet v3 model trained on the COCO dataset. The model can detect and classify everyday objects like people, cars, animals, traffic signs, and more 🚀.

---

## **✨ Features**

* 🎥 Real-time object detection on images and video streams

* 📦 Pre-trained SSD MobileNet v3 (COCO dataset)

* 🖼️ Bounding boxes \+ class labels displayed

* 🐍 Implemented in Python with OpenCV

* ⚡ Lightweight & efficient — runs on CPU or GPU

---

## **📂 Dataset / Labels**

This project uses the **COCO dataset** (80 object categories), including:

**People & Vehicles:** Person, Bicycle, Car, Motorbike, Airplane, Bus, Train, Truck  
 **Animals:** Dog, Cat, Bird, Horse, Cow, Elephant, Zebra, Giraffe  
 **Everyday Items:** Backpack, Umbrella, Laptop, Phone, Cup, Chair, Sofa, etc.

---

## **🛠️ Tech Stack**

* **Language:** Python

* **Libraries:** OpenCV, Matplotlib, NumPy

* **Model:** SSD MobileNet v3 (pre-trained on COCO dataset)

---

## **⚙️ Installation**

Clone this repository:

git clone https://github.com/Songram-Biswas/object-detection-opencv.git  
cd object-detection-opencv

Install dependencies:

pip install opencv-python matplotlib numpy

Download the model files and place them in the project root folder:

* `frozen_inference_graph.pb`

* `ssd_mobilenet_v3_large_coco_2020_01_14.pbtxt`

* `Labels.txt` (COCO class labels)

---

## **▶️ Usage**

Run object detection on an **image**:

python detect.py \--image input.jpg

Run object detection on a **video or webcam**:

python detect.py \--video 0   \# 0 for webcam

---

## **🚀 Future Improvements**

* Add support for YOLOv8 / Faster R-CNN

* Deploy with Flask / Streamlit web app

* Optimize for edge devices (Raspberry Pi, Jetson Nano)

---

## **👨‍💻 Author**

👋 Created by [Songram Biswas](https://github.com/Songram-Biswas)  
 💼 Open to work in AI, Computer Vision, and Data Science  
 🌐 Connect with me on [LinkedIn](https://www.linkedin.com/in/songram-biswas-b156a8380)

---

## **⭐ Contribute**

Want to improve this project? Feel free to fork, submit PRs, or open issues.  
 If you like this repo, don’t forget to ⭐ star it\!

