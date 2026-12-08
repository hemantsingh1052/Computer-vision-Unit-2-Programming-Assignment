Name-Adarsh Pandey
Roll.no-2402309007
Section-A
Chosen project-Face Detection and Counting
Aim-Detect frontal faces, draw green bounding boxes and print the number of detected faces. Detection locates faces; it does not recognize identities.
Installation:python --version python 
            -m pip install opencv-python
Run commands:python face_detection.py
Explanation and output:
import cv2: Loads OpenCV. 
imread / if / raise SystemExit: Reads the image; if loading fails, stops with a message. 
cvtColor(img, COLOR_BGR2GRAY): Converts colour to grayscale. cv2.data.haarcascades / CascadeClassifier(path): Locates and loads the pretrained face detector included with OpenCV. 
detectMultiScale(gray, 1.1, 5): Detects faces at different sizes. 1.1 is the scale factor; 5 is minNeighbors, which helps reject weak detections. 
for (x, y, w, h) in faces: Repeats for each face; x,y are top-left coordinates and w,h are width and height. 
rectangle(img, (x,y), (x+w,y+h), (0,255,0), 2): Draws a green rectangle in BGR colour order, with thickness 2 pixels. 
print / len(faces): Prints the number of detections. 
imwrite / imshow / waitKey(0) / destroyAllWindows: Saves and displays the image, waits for a key and closes the windows.
![Sample output](screenshot_1.png)

