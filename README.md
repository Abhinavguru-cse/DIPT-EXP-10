# Exp-10-IMPLEMENTATION-OF-OPENING-AND-CLOSING

## Name: ABHINAV GURU R

## Reg No: 212225040009

## Aim

To implement opening and closing operations on an image using OpenCV and Python for performing morphological image processing.

## Software Required

- Anaconda - Python 3.7
- OpenCV
- NumPy
- Matplotlib

## Algorithm

Step 1 Import all the necessary modules for the program.

Step 2 Create a blank image using NumPy.

Step 3 Add text to the image using the `cv2.putText()` function.

Step 4 Create a 3 × 3 kernel using NumPy.

Step 5 Display the input image containing the text.

Step 6 Apply the opening operation using `cv2.morphologyEx()` with `cv2.MORPH_OPEN`. Opening is performed using erosion followed by dilation.

Step 7 Display the result of the opening operation.

Step 8 Apply the closing operation using `cv2.morphologyEx()` with `cv2.MORPH_CLOSE`. Closing is performed using dilation followed by erosion.

Step 9 Display the result of the closing operation.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Import necessary modules

# Step 2: Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Step 3: Add text on the image
font = cv2.FONT_HERSHEY_SIMPLEX

cv2.putText(
    image,
    'ABHINAV GURU R',
    (100, 250),
    font,
    1,
    (255, 255, 255),
    2,
    cv2.LINE_AA
)

# Step 4: Create a 3x3 kernel
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image with Text")
plt.axis('off')

# Step 5: Apply Opening
# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(
    image,
    cv2.MORPH_OPEN,
    kernel
)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))
plt.title("Opening Operation")
plt.axis('off')

# Step 6: Apply Closing
# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(
    image,
    cv2.MORPH_CLOSE,
    kernel
)

# Display the result of Closing
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))
plt.title("Closing Operation")
plt.axis('off')
```

## Output

**Input Image with Text**

<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/8ac03630-f666-4cde-bf50-d4846bb921cf" />


**Opening Operation**

<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/87285313-6bdf-44c7-a4c3-3a2bd4eb4c3d" />


**Closing Operation**

<img width="389" height="411" alt="image" src="https://github.com/user-attachments/assets/14545ec1-559e-439c-be95-4b1c537c32b7" />


## Result

Thus, the opening and closing operations were implemented successfully using OpenCV and Python. The input image, opening operation, and closing operation were displayed successfully.
