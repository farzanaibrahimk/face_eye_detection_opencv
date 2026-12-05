#Face and Eye Detection Using OpenCV

##Overview

A computer vision learning project that explores face and eye detection in images, recorded videos and live webcam feeds using Python and OpenCV. The project uses pre-trained Haar Cascade classifiers for automatic detection and bounding boxes for visualisation.

##Features
- Manual facial bounding-box demonstration on a single image
- Automatic multiple-face detection in group photographs
- Real-time face detection using a webcam
- Face detection in recorded videos
- Eye detection in recorded videos and live webcam feeds
- Visualisation of detected regions using bounding boxes

##Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook
- Haar Cascade Classifiers (pre-trained XML models)

##Methodology
1. Load an image, recorded video or webcam feed using OpenCV.
2. Preprocess the input, including grayscale conversion in the video and webcam workflows.
3. Load the appropriate pre-trained Haar Cascade classifier.
4. Detect faces or eyes using detectMultiScale().
5. Draw bounding boxes around detected regions.
6. Display results and save selected image outputs.
The first notebook demonstrates manual bounding-box drawing before progressing to automatic detection in subsequent notebooks.

## Project Structure

```text
face_eye_detection_opencv/
├── Assets/       # Sample images and videos
├── Models/       # Haar Cascade XML classifiers
├── Outputs/      # Example detection results
├── 01_single_face_detection.ipynb
├── 02_group_face_detection.ipynb
├── 03_group_face_detection.ipynb
├── 04_webcam_face_detection.ipynb
├── 05_video_face_detection.ipynb
├── 06_video_eye_detection.ipynb
├── 07_live_video_eye_detection.ipynb
├── README.md
└── Requirements.txt
```

##Getting Started
1. Clone or download the repository.
2. Open a terminal in the project root directory.
3. Install the dependencies:
pip install -r Requirements.txt
4. Open the notebooks in VS Code or Jupyter Notebook using a Python kernel. Run them from the project root so the relative asset paths resolve correctly.
5. For video and webcam notebooks, press q in the OpenCV window to stop detection. Webcam notebooks require a local camera and graphical desktop environment.

##Sample Results

Group Face Detection
Video Face Detection
Eye Detection

##Limitations
Detection performance depends on lighting, face orientation, occlusion and image quality. This project uses classical computer vision rather than deep learning and does not perform face recognition or identity verification. No formal accuracy benchmark has been conducted.

##Learning Outcomes
- Image processing and colour-space conversion
- Working with pre-trained Haar Cascade classifiers
- Face and eye detection using OpenCV
- Video frame processing and webcam integration
- Visualisation using bounding boxes and Matplotlib

- Author
Farzana Ibrahim

Author
Faa Irahim
GitHub
