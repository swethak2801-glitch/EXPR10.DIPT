# EXP_10
### NAME: SWETHA K
### REG NO.: 212225040450
# OPENING--AND-CLOSING
## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV
## Algorithm:
### Step1:
Import the necessary packages

### Step2:
Create the Text using cv2.putText

### Step3:
Create the structuring element

### Step4:
Use Opening operation

### Step5:
Use Closing Operation
 
## Program:

``` Python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Step 2: Create an input image containing foreground objects
image = np.zeros((300, 600), dtype=np.uint8)

# Add foreground text
cv2.putText(image, 'OPEN CV', (80, 170),
            cv2.FONT_HERSHEY_SIMPLEX, 2.5, 255, 7, cv2.LINE_AA)

# Add small foreground noise
np.random.seed(10)
for i in range(100):
    x = np.random.randint(0, image.shape[1])
    y = np.random.randint(0, image.shape[0])
    image[y, x] = 255

# Add small black holes inside/around foreground region
for i in range(25):
    x = np.random.randint(100, 500)
    y = np.random.randint(100, 190)
    cv2.circle(image, (x, y), 2, 0, -1)

# Step 3: Display the original image
plt.figure(figsize=(10, 4))
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')
plt.show()

# Step 4: Create a structuring element
kernel = np.ones((5, 5), np.uint8)

print("Structuring Element:")
print(kernel)

# Step 5: Morphological Opening
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

plt.figure(figsize=(10, 4))
plt.imshow(opened_image, cmap='gray')
plt.title('Morphological Opening')
plt.axis('off')
plt.show()
# Step 6: Morphological Closing
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

plt.figure(figsize=(10, 4))
plt.imshow(closed_image, cmap='gray')
plt.title('Morphological Closing')
plt.axis('off')
plt.show()

# Step 7: Compare Original, Opened and Closed images
plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(opened_image, cmap='gray')
plt.title('Opened Image')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(closed_image, cmap='gray')
plt.title('Closed Image')
plt.axis('off')

plt.tight_layout()
plt.show()


```
## Output:

### Display the input Image
<img width="790" height="438" alt="image" src="https://github.com/user-attachments/assets/541b74b6-12b5-4127-b344-c5418dd94004" />

### Display the result of Opening
<img width="792" height="441" alt="image" src="https://github.com/user-attachments/assets/29d86168-f184-46fc-8a9f-dc68971b303c" />


### Display the result of Closing
<img width="805" height="442" alt="image" src="https://github.com/user-attachments/assets/81f70ff9-71f0-4c6d-ab9e-e11f4b32b746" />


## Result
Thus the Opening and Closing operation is used in the image using python and OpenCV.
