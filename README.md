# Image Segmentation Using Thresholding Techniques in OpenCV

## Aim

To segment an image using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

The program performs the following operations:

- Global Thresholding
- Adaptive Thresholding
- Otsu's Thresholding

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Load the input image using OpenCV.

### Step 3:

Convert the input image into grayscale format.

### Step 4: Global Thresholding

- Select a fixed threshold value.
- Apply thresholding to separate foreground and background pixels.
- Display the thresholded image.

### Step 5: Adaptive Thresholding

- Compute threshold values for small regions of the image.
- Apply Adaptive Mean Thresholding.
- Apply Adaptive Gaussian Thresholding.
- Display the segmented images.

### Step 6: Otsu's Thresholding

- Automatically determine the optimal threshold value.
- Apply Otsu's thresholding technique.
- Display the segmented image.

### Step 7:

Compare the results obtained from Global, Adaptive, and Otsu's thresholding methods.

## Program

## Developed By

**Name:** S VASUNTHARA SAI

**Register No:** 212224230297

## Output

### ORIGINAL IMAGE
<img width="265" height="205" alt="image" src="https://github.com/user-attachments/assets/4ad473eb-03ee-4847-b21b-7bf5790b1b9c" />


### Original Grayscale Image

- The grayscale version of the input image is displayed.
- Serves as the input for thresholding operations.
  
<img width="261" height="200" alt="image" src="https://github.com/user-attachments/assets/c30778b7-74c4-4d2a-962d-15b77b3b18c8" />


### Global Thresholding

- Original image is displayed.
- Thresholded image is displayed.
- A fixed threshold value is used for segmentation.
- Pixels are classified as foreground or background.

<img width="257" height="206" alt="image" src="https://github.com/user-attachments/assets/b21b9aa1-ea2b-4dd0-b969-6e29606f9717" />


### Adaptive Thresholding

- Original image is displayed.
- Adaptive Mean Thresholded image is displayed.
- Adaptive Gaussian Thresholded image is displayed.
- Threshold values vary across different regions of the image.
- Suitable for images with uneven illumination.

<img width="262" height="206" alt="image" src="https://github.com/user-attachments/assets/fc25cfa3-6599-4a49-918a-cd18e34c78fe" />


### Otsu's Thresholding

- Original image is displayed.
- Otsu segmented image is displayed.
- Optimal threshold value is calculated automatically.
- Produces improved segmentation for bimodal histograms.

<img width="258" height="212" alt="image" src="https://github.com/user-attachments/assets/e57f6399-d85f-4995-88bc-d4cabe40abfa" />


## Result

Thus, image segmentation is successfully performed using **Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding** techniques in OpenCV. 
