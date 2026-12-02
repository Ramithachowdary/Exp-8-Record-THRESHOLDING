# Exp-8-Record-THRESHOLDING

## Name: RAMITHA CHOWDARY S

## Reg No: 212224240130

## Aim

To segment the image using Global Thresholding, Adaptive Thresholding and Otsu's Thresholding using Python and OpenCV.

## Software Required

- Anaconda - Python 3.7
- OpenCV
- NumPy
- Matplotlib

## Algorithm

Step 1 Import all the necessary modules for the program.

Step 2 Read an image using the `cv2.imread()` function and convert the image into grayscale using `cv2.cvtColor()`.

Step 3 Apply Global Thresholding using `cv2.threshold()` with a threshold value of 127.

Step 4 Apply Adaptive Thresholding using `cv2.adaptiveThreshold()` with the Gaussian adaptive method.

Step 5 Apply Otsu's Thresholding using `cv2.threshold()` with `cv2.THRESH_OTSU` to determine the optimal threshold value automatically.

Step 6 Display the original image along with the Global Thresholding, Adaptive Thresholding and Otsu's Method results using Matplotlib.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Read the image and convert to grayscale
image = cv2.imread('ramitha.png')  # Replace with your image file path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)  # Convert to grayscale

# Original Image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert from BGR to RGB for display
plt.title("Original Image")
plt.axis('off')
plt.show()

# Step 3: Use Global Thresholding to segment the image
# Apply global thresholding with a threshold value of 127
_, global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)

# Step 4: Use Adaptive Thresholding to segment the image
# Apply adaptive thresholding using Gaussian method
adaptive_thresholded = cv2.adaptiveThreshold(gray_image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)

# Step 5: Use Otsu's method to segment the image
# Apply Otsu's method for optimal thresholding
_, otsu_thresholded = cv2.threshold(gray_image, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)

# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

# Global Thresholding
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

# Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')

# Otsu's Method
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')

# Show the plot
plt.tight_layout()
plt.show()
```

## Output

**Original image**

<img src="output/01.png" alt="Original image" width="400">

**Global, Adaptive and Otsu's thresholding**

<img src="output/02.png" alt="Global, Adaptive and Otsu's thresholding" width="400">

## Result

Thus, the image was segmented using Global Thresholding, Adaptive Thresholding and Otsu's Thresholding using Python and OpenCV, and the results were displayed successfully.
