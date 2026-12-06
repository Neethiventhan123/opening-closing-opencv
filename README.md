# Opening and Closing Operations Using OpenCV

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

**Name:** Neethiventhan.N

**Register No:** 212223100038

## Output

### Original Image

- The input image is displayed.
- The image serves as the source for morphological processing.

<img width="535" height="427" alt="Screenshot 2026-11-18 at 8 53 15 AM" src="https://github.com/user-attachments/assets/1f9f23b7-8ddd-4add-9301-143d9a0f0063" />


### Opening Operation

- Original image is displayed.
- Opened image is displayed.
- Small foreground noise is removed.
- Thin protrusions and isolated pixels are eliminated.
- Object boundaries become smoother.

<img width="974" height="392" alt="Screenshot 2026-11-18 at 8 53 23 AM" src="https://github.com/user-attachments/assets/7fc7b245-e300-4541-b212-1727c4b56c9e" />

### Closing Operation

- Original image is displayed.
- Closed image is displayed.
- Small holes and gaps inside objects are filled.
- Broken regions are connected.
- Object boundaries become more continuous.

<img width="979" height="390" alt="Screenshot 2026-11-18 at 8 53 27 AM" src="https://github.com/user-attachments/assets/0ccc1d7e-eaaa-41b1-b1ac-0de906e181e6" />

<img width="978" height="267" alt="Screenshot 2026-11-18 at 8 53 33 AM" src="https://github.com/user-attachments/assets/ff363241-4fea-4bbc-baf3-8149419b0887" />

<img width="308" height="93" alt="Screenshot 2026-11-18 at 8 53 36 AM" src="https://github.com/user-attachments/assets/f630bb65-9619-47d2-abde-9bc9ea80463f" />

## Applications

### Opening

- Noise removal in binary images.
- Separation of connected objects.
- Preprocessing for object detection.

### Closing

- Filling small holes in objects.
- Connecting nearby components.
- Enhancing segmented regions.

## Advantages

### Opening

- Removes unwanted foreground noise.
- Preserves major object structures.
- Improves segmentation quality.

### Closing

- Restores object continuity.
- Eliminates small background gaps.
- Improves object representation.

## Result

Thus, the morphological operations **Opening** and **Closing** are successfully implemented using OpenCV. 
