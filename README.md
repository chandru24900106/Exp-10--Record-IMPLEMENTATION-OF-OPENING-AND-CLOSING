# Exp-10--IMPLEMENTATION-OF-OPENING-AND-CLOSING

## Name - CHANDRU V
## Register Number - 212224230043

## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
- Anaconda
- Python 3.7
- OpenCV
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
```
# Import the necessary packages
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image

image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'CHANDRU V', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create the structuring element
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')


# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')


# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')
```

## Output:

### Display the input Image

<img width="595" height="547" alt="image" src="https://github.com/user-attachments/assets/f349fa64-30ed-4c5d-aff8-d4a2567a53b5" />

### Display the result of Opening

<img width="582" height="523" alt="image" src="https://github.com/user-attachments/assets/32b77f96-4ed9-4735-86d6-1021417db865" />


### Display the result of Closing

<img width="548" height="517" alt="image" src="https://github.com/user-attachments/assets/d5b5b1f5-06a5-4c82-80b3-e7461f3e623c" />


## Result
Thus the Opening and Closing operation is used in the image using python and OpenCV.
