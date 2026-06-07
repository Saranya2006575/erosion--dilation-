# Implementation-of-Erosion-and-Dilation
## Aim
To implement Erosion and Dilation using Python and OpenCV.
## Software Required
1. Anaconda - Python 3.7
2. OpenCV
## Algorithm:
### Step1:
import the neccesary packages
### Step2:
create the text using cv2.put Text
### Step3:
create the structuting element
### Step4:
Erodde the image
### Step5:
Dilate the image
 
## Program:
### Saranya
### 212224240146
``` Python
# Import the necessary packages
import cv2
import numpy as np
import matplotlib.pyplot as plt


# Create the Text using cv2.putText
# Create a blank image
image = np.zeros((500, 600, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Saranya J', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create the structuring element

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

# Erode the image


# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)
# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('off')

# Dilate the image
# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)
# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('off')

```
## Output:

### Display the input Image

<img width="456" height="459" alt="image" src="https://github.com/user-attachments/assets/739bb86e-0c98-45eb-a0c6-769f30ecbc81" />


### Display the Eroded Image

<img width="486" height="459" alt="image" src="https://github.com/user-attachments/assets/a4067849-d641-4f44-8974-0fe2fe848dc5" />


### Display the Dilated Image

<img width="435" height="459" alt="image" src="https://github.com/user-attachments/assets/6868c3b4-6d96-41a2-ac8c-76573ccc975c" />


## Result
Thus the generated text image is eroded and dilated using python and OpenCV.
