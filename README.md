# Exp 12 – Face Detection using Haar Cascades with OpenCV and Matplotlib
# Name: Sowmiya R
# Reg No: 212225040420

## Aim

To write a Python program using OpenCV to perform the following image processing operations:

i) Perform ROI (Region of Interest) segmentation in an image using Bitwise AND.

ii) Perform handwriting detection in an image using edge detection and contours.

iii) Perform object detection with labels in an image using the MobileNet-SSD model.

## Software Required

- Anaconda – Python 3.7 or above
- OpenCV library (`opencv-python`)
- NumPy library (`numpy`)
- Matplotlib library (`matplotlib`)
- Jupyter Notebook or any Python IDE (e.g., VS Code, PyCharm)
- MobileNet-SSD pretrained model files (`deploy.prototxt` and `mobilenet_iter_73000.caffemodel`)

## Algorithm

### I) ROI Segmentation in an Image using Bitwise AND

- Step 1: Import the necessary libraries: `cv2`, `numpy`, and `matplotlib.pyplot`.
- Step 2: Read the input image using `cv2.imread()`.
- Step 3: Convert the image from BGR to RGB using `cv2.cvtColor()`.
- Step 4: Display the original image using `plt.imshow()`.
- Step 5: Define the Region of Interest (ROI) using the coordinates `[100:420, 200:550]`.
- Step 6: Create a blank mask using `np.zeros_like()` with the same size as the original image.
- Step 7: Place the selected ROI on the mask.
- Step 8: Perform bitwise AND operation using `cv2.bitwise_and()` to extract the ROI.
- Step 9: Convert the segmented image from BGR to RGB and display the result using Matplotlib.

### II) Handwriting Detection in an Image

- Step 1: Import the required libraries: `cv2`, `numpy`, and `matplotlib.pyplot`.
- Step 2: Read the input handwriting image using `cv2.imread()`.
- Step 3: Convert the image from BGR to RGB for displaying.
- Step 4: Display the original image.
- Step 5: Convert the input image into grayscale using `cv2.cvtColor()`.
- Step 6: Apply Gaussian Blur using `cv2.GaussianBlur()` with a 5×5 kernel to reduce noise.
- Step 7: Apply Canny Edge Detection using `cv2.Canny()` with threshold values 50 and 150.
- Step 8: Find the external contours using `cv2.findContours()`.
- Step 9: Filter the contours based on area greater than 50 pixels.
- Step 10: Find the bounding rectangles using `cv2.boundingRect()`.
- Step 11: Draw green rectangles around the detected handwriting regions using `cv2.rectangle()`.
- Step 12: Display the final handwriting detection result using Matplotlib.

### III) Object Detection with Labels in an Image using MobileNet-SSD

- Step 1: Import the required libraries: `cv2`, `numpy`, and `matplotlib.pyplot`.
- Step 2: Download and load the MobileNet-SSD configuration file (`deploy.prototxt`) and weights file (`mobilenet_iter_73000.caffemodel`).
- Step 3: Load the pretrained model using `cv2.dnn.readNetFromCaffe()`.
- Step 4: Define the class labels for the 20 object categories supported by the model.
- Step 5: Read the input image using `cv2.imread()` and obtain its height and width.
- Step 6: Convert the image from BGR to RGB for displaying.
- Step 7: Create a blob from the input image using `cv2.dnn.blobFromImage()` with a size of 300×300.
- Step 8: Set the input blob to the network using `net.setInput()`.
- Step 9: Perform object detection using `net.forward()`.
- Step 10: Check the confidence score of each detection and consider detections with confidence greater than 0.5.
- Step 11: Extract the class index, object label, and bounding box coordinates.
- Step 12: Draw green bounding boxes around detected objects using `cv2.rectangle()`.
- Step 13: Display the detected object labels using `cv2.putText()`.
- Step 14: Display the final object detection result using Matplotlib.

## Output

### Original Input Image for ROI Segmentation
<img width="372" height="355" alt="image" src="https://github.com/user-attachments/assets/1bad4a8e-a908-44ab-b4b0-4d7ec813353b" />

###  Extracted Region of Interest (ROI)
<img width="462" height="347" alt="image" src="https://github.com/user-attachments/assets/93e054bb-3c0e-43f3-a0b0-f8a04c8376f2" />

### Original Handwriting Image
<img width="547" height="322" alt="image" src="https://github.com/user-attachments/assets/3221af20-2e06-4adb-93c0-17ff246aab3d" />

### Canny Edge Detection Output
<img width="591" height="326" alt="image" src="https://github.com/user-attachments/assets/39e59565-2846-4720-8256-9d08640e1660" />

### Handwriting Detection 
<img width="582" height="322" alt="image" src="https://github.com/user-attachments/assets/790a0a0c-4332-436d-b3c5-4a9b21ababf4" />

### MobileNet-SSD Object Detection Output with Labels and Bounding Boxes
<img width="480" height="337" alt="image" src="https://github.com/user-attachments/assets/796a45cc-f4a2-4c5e-8078-48b9feeb377a" />


## Result

Thus, ROI segmentation using Bitwise AND, handwriting detection using Canny Edge Detection and contours, and object detection using the MobileNet-SSD pretrained model were successfully implemented using Python and OpenCV.
