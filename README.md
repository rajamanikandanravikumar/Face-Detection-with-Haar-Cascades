# Face-Detection-with-Haar-Cascades

## AIM

To perform face and eye detection in static images and real-time webcam video using OpenCV Haar Cascade classifiers.

## TOOLS AND TECHNOLOGIES

- Programming Language: Python

- Development Environment: Anaconda, Jupyter Notebook

- Libraries: OpenCV, NumPy, Matplotlib and IPython

- Classifiers: Haar Cascade Face and Eye classifiers

- Hardware: Computer and Webcam

  
## ALGORITHM

1. Import the required Python libraries and load the input images.

2. Convert the colour images into grayscale and display them.

3. Load the pre-trained face and eye Haar Cascade XML classifiers.

4. Detect faces using the detectMultiScale() function and draw rectangles around them.

5. Extract the face regions, apply image preprocessing and detect eyes with suitable bounding boxes.

6. Capture real-time webcam frames, convert them into grayscale and perform face detection.

7. Display the processed video frames, stop the video capture and release the webcam resources.


## RESULT

Face and eye detection was implemented using Haar Cascade classifiers in static images. Image preprocessing improved eye detection, and the face detection function was extended to process real-time webcam video frames.
