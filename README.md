# Exp-10--Record-IMPLEMENTATION-OF-OPENING-AND-CLOSING
# Opening and Closing Operations Using OpenCV
# Name: INDHU V
# Reg Number: 212225040132
## Aim

To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

The program performs the following operations:

- Morphological Opening
- Morphological Closing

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

Create or load an input image containing foreground objects.

### Step 3:

Display the original image.

### Step 4:

Create a structuring element (kernel) of suitable size.

### Step 5: Opening Operation

- Apply the Opening operation using the structuring element.
- Opening consists of Erosion followed by Dilation.
- Remove small foreground noises while preserving the shape of larger objects.
- Display the opened image.

### Step 6: Closing Operation

- Apply the Closing operation using the structuring element.
- Closing consists of Dilation followed by Erosion.
- Fill small holes and gaps within foreground objects.
- Display the closed image.

### Step 7:

Compare the original, opened, and closed images.

## Program

## Developed By

**Name:**  VAIDEESHWARAN G

**Register No:**  212225240178

## Program
```
# Step 1: Import required libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt
```
```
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
```
```
# Step 3: Display the original image
plt.figure(figsize=(10, 4))
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')
plt.show()
```

## Output

<img width="611" height="302" alt="image" src="https://github.com/user-attachments/assets/6d4fa42e-6ce8-482c-9b30-acee78dd8c28" />

## Program
```
# Step 4: Create a structuring element
kernel = np.ones((5, 5), np.uint8)

print("Structuring Element:")
print(kernel)
```
## Output

<img width="312" height="141" alt="image" src="https://github.com/user-attachments/assets/81954a69-7102-48bc-884d-9131ca681569" />

## Program
```
# Step 5: Morphological Opening
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

plt.figure(figsize=(10, 4))
plt.imshow(opened_image, cmap='gray')
plt.title('Morphological Opening')
plt.axis('off')
plt.show()
```

## Output

<img width="536" height="290" alt="image" src="https://github.com/user-attachments/assets/0e267958-6e3e-4173-8f8a-12cf6a6c116b" />

## Program
```
# Step 6: Morphological Closing
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

plt.figure(figsize=(10, 4))
plt.imshow(closed_image, cmap='gray')
plt.title('Morphological Closing')
plt.axis('off')
plt.show()
```

## Output

<img width="532" height="288" alt="image" src="https://github.com/user-attachments/assets/7827b1fd-6b47-4b1f-9c34-69b022eed3b3" />

## Program
```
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

## Output

<img width="1231" height="230" alt="image" src="https://github.com/user-attachments/assets/548c3c62-9ed7-450e-8375-cb8343ed0c89" />


## Result

Thus, the morphological operations **Opening** and **Closing** are successfully implemented using OpenCV. 
