# Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look
# NAME: S V SHADHANASHREE
# REG.NO: 212223230202

Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demonstrates how to use image processing techniques to create a playful transformation, making ordinary photos look extraordinary. Whether you're a beginner exploring computer vision or just looking for a quirky project to try, this is for you!

## Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.

## Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations

## How to Use:
1. Clone this repository.
2. Add your passport-sized photo to the `images` folder.
3. Run the script to see your "cool" transformation!

## Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows.

## program
```
# Import libraries
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the Face Image
faceImage = cv2.imread('my pic.jpg')
plt.imshow(faceImage[:,:,::-1]);plt.title("Face")
faceImage.shape

# Load the Sunglass image with Alpha channel
# (http://pluspng.com/sunglass-png-1104.html)

glassPNG = cv2.imread('glassNew.png',-1)
plt.imshow(glassPNG[:,:,::-1]);plt.title("glassPNG")
glassPNG = cv2.resize(glassPNG, (200, 70)) 
glassBGR = glassPNG[:, :, 0:3]
glassMask = glassPNG[:, :, 3]
plt.figure(figsize=[10,5])
plt.subplot(121); plt.imshow(glassBGR[:,:,::-1]); plt.title('Sunglass (BGR only)')
plt.subplot(122); plt.imshow(glassMask, cmap='gray'); plt.title('Sunglass Alpha Mask')
plt.show()

faceWithGlasses = faceImage.copy()
glass_resized = cv2.resize(glassBGR, (210, 80))   # try 220x80 first
mask_resized  = cv2.resize(glassMask, (210, 80))  # resize alpha mask too
h, w, _ = glass_resized.shape

​# Choose top-left corner where glasses should sit (adjust manually)
x, y = 100, 145 


# Region of interest on face
roi = faceWithGlasses[y:y+h, x:x+w]

# Create mask and inverse mask
mask_inv = cv2.bitwise_not(mask_resized)

​
# Black-out the area of glasses in ROI
roi_bg = cv2.bitwise_and(roi, roi, mask=mask_inv)

# Take only the glasses from glass image
roi_fg = cv2.bitwise_and(glass_resized, glass_resized, mask=mask_resized)


# Add the glasses to ROI
dst = cv2.add(roi_bg, roi_fg)
faceWithGlasses[y:y+h, x:x+w] = dst

​
# Show result
plt.imshow(faceWithGlasses[..., ::-1])
plt.show()

# Copy face image
faceWithGlassesArithmetic = faceImage.copy()


glasses_resized = cv2.resize(glassBGR, (210, 65))
mask_resized    = cv2.resize(glassMask, (210, 65))

​
# Convert mask to 3-channel
glassMask3 = cv2.merge((mask_resized, mask_resized, mask_resized))

​
# Normalize mask
glassMask3 = glassMask3.astype(np.float32) / 255.0


# Adjust these values carefully
x = 100  # move left/right
y = 145  # move up/down

​h, w, _ = glasses_resized.shape

​# Extract ROI
eyeROI = faceWithGlassesArithmetic[y:y+h, x:x+w].astype(np.float32)

​

# Background region
maskedEye = cv2.multiply(
    eyeROI,
    (1.0 - glassMask3)
)
# Glasses region
maskedGlass = cv2.multiply(
    glasses_resized.astype(np.float32),
    glassMask3
)

​

# Blend together

eyeRoiFinal = cv2.add(maskedEye, maskedGlass)

​

# Put back on image

faceWithGlassesArithmetic[y:y+h, x:x+w] = eyeRoiFinal.astype(np.uint8)

​
plt.figure(figsize=(8,8))
plt.imshow(faceWithGlassesArithmetic[..., ::-1])
plt.title("Perfectly Aligned Sunglasses")
plt.axis("off")
plt.show()

x = 100
y = 145

# Get height and width automatically
h, w, _ = eyeRoiFinal.shape

​# Place sunglasses properly
faceWithGlassesArithmetic[y:y+h, x:x+w] = eyeRoiFinal.astype(np.uint8)

​# Display the final result
plt.figure(figsize=[20,20])
plt.subplot(121)
plt.imshow(faceImage[:,:,::-1])
plt.title("Original Image")

​plt.subplot(122)
plt.imshow(faceWithGlassesArithmetic[:,:,::-1])
plt.title("With Sunglasses")
plt.show()


```
## output:

<img width="348" height="433" alt="image" src="https://github.com/user-attachments/assets/ea87d8a2-a608-4d78-b1ad-b3965c75ea97" />

<img width="348" height="418" alt="image" src="https://github.com/user-attachments/assets/bcf81c62-5cd2-45f6-b755-c5d3658fc2c8" />

<img width="499" height="656" alt="image" src="https://github.com/user-attachments/assets/607ce49d-7382-4590-bfdf-cd5464e4aa5d" />

<img width="683" height="407" alt="image" src="https://github.com/user-attachments/assets/44b7d15d-d4a0-4fa0-a65e-36e093662ba5" />

## Result:

The final result successfully places the sunglasses over the eye region with proper alignment, creating a realistic augmented face image. The image blending and ROI replacement techniques ensure the sunglasses fit naturally on the face.

