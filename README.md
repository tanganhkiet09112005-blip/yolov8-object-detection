#  YOLOv8 Object Detection Pipeline

Project implementing an end-to-end pipeline for object detection (Computer Vision) using the YOLOv8 architecture.

##  System Pipeline (End-to-End Pipeline)
1. **Data Collection (`get_data.py`):** Write a script using OpenCV to process video, automatically extract image frames at intervals to prepare for the labeling process.
2. **Model Training (`train.py`):** Set up configurations and train the YOLOv8 model on a custom dataset. Optimize hyperparameters (imgsz, epochs, batch).
3. **Real-time Inference (`detect.py`):** Deploy weights (`best.pt`) to detect objects directly through the Webcam stream with low latency.

##  Technologies & Libraries
* **Language:** Python
* **Computer Vision:** OpenCV (`cv2`)
* **AI Model:** Ultralytics (YOLOv8)

## 📸 Demo Image
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/0fa784ae-0f44-4bef-b31f-8e1c843eb3bb" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/6dd08d9b-3bd8-4581-93ae-b90156353568" />
<img width="1844" height="1063" alt="image" src="https://github.com/user-attachments/assets/7ee10410-7bea-46cb-8102-91b2d64c40ab" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/9650ddb0-149c-4cf9-86cb-6c6bcf57361e" />



