
## Process 

The steps for creating a hybrid image are as follows:

1.  **Select two similar images**: The first step is to select two
    images with similar content and features, as this makes it easier to
    combine them and produce a convincing hybrid image.

2.  **Align the images**: Resize and rotate the images such that the
    object on first image will be perfectly located on top of the object
    on the other image.

3.  **Filter the images**: Apply a low-pass filter to one image to
    extract the low-frequency content, and a high-pass filter to the
    other image to extract the high-frequency content.

4.  **Experiment with weights**: Experiment with different weights to
    control the relative dominance of the low-pass and high-pass filter.

5.  **Combine the filtered images**: Combine the filtered images by
    adding them, to produce the final hybrid image.


## Final results 

The final result of a hybrid image is a composite image that merges the
low-frequency content from one image with the high-frequency content
from another image. The low-frequency content provides the overall
structure and the dominant features of the image, while the
high-frequency content provides the fine details and sharp edges of the
image.


## Gaussian/Laplacian pyramid 


The Laplacian pyramid is a sequence of the difference between each level
of the Gaussian pyramid and the upsampled version of the next level. The
Laplacian pyramid represents the high-frequency content of the image,
which corresponds to the fine details and sharp edges in the image. The
Laplacian pyramid provides a multi-scale representation of the image's
high-frequency content, where each level of the pyramid represents a
different scale or level of detail of the image.


# Image enhancement 
The purpose of image enhancement is to improve the visual quality of an
image by adjusting its contrast, brightness, sharpness, and other
attributes. Image enhancement techniques can be used to make an image
clearer, more detailed, and easier to understand.


## Contrast enhancement 
Histogram equalization is often considered a good method for contrast
enhancement because it works by redistributing the intensities of the
pixels in an image such that the resulting histogram is more uniform,
which can result in an image with a higher dynamic range and improved
contrast.


## Color enhancement 

