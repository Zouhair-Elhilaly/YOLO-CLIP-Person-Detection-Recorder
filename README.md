# YOLO-CLIP Smart Surveillance System

## Project Idea
This project is a smart surveillance system that detects and tracks people in videos using YOLO object detection. It leverages CLIP embeddings to recognize whether a detected person has already appeared in the database. Only new persons trigger video recording, reducing storage usage and focusing on unique events.

Key features:
- **Motion Detection:** Detects moving objects in the video before running heavy YOLO inference.  
- **YOLO Object Detection:** Detects persons with bounding boxes and confidence scores.  
- **CLIP-based Image Recognition:** Checks if a detected person already exists in the dataset.  
- **Video Recording:** Automatically records only new persons, storing video clips efficiently.  

---

## Installation

```bash
# Install required packages
pip install opencv-python pillow matplotlib torch torchvision
pip install ftfy regex
pip install git+https://github.com/openai/CLIP.git
pip install ultralytics  # for YOLOv8
