Dandere2x is essentially a very primate compression algorithm built around different constraints.

## Normal Compression vs Waifu2x Compression

While Dandere2x is a compression algorithm for Waifu2x, it differs in many ways from a normal compression algorithm due to undesired restrictions.

### Compression (Codecs such a 265 or AV1)

- Bandwidth/space is limited

- Encoding time not as relevant 

- Any sized blocks

- Perfect information, we have access to every piece of information within a video. 

### Waifu2x Optimization (Dandere2x) 

- Bandwidth/space is not limited

- Encoding / Processing time must be faster than strictly using waifu2x

- Block size capped due to how Waifu2x was trained

- Non-perfect information, Waifu2x affects blocks after being processed, so the final 
  image is unknown until it's produced.





# Dandere2x Architecture - Python

## General Description

Dandere2x - python is much simpler to operate than Dandere2xC++.

Whereas Dandere2x C++ does the cost-intensive functions, such as matching blocks and performing corrections, Dandere2x Python is a software that does all the other managing, such as stitching images together, saving images, extracting files, etc.

## Major Tasks of Dandere2x Python

- Starting subtasks, such as FFMPEG to extract frames, Waifu2x-Caffe, or Dandere2xCpp

- Create folders

- Parse User inputs

- Create images using the vectors produced by Dandere2xCpp

- Merge images together using upscaled images and vectors produced by Dandere2xCpp

- Saving images

# Dandere2x Architecture (Overview) - C++

## General Description

The cost of intensive functions within Dandere2x happen within the C++ module. Matching blocks, performing corrections are very intensive tasks, and thus needs to be done in a more cost-sensitive language than Python. It's worth noting that only image PROCESSING happens within c++, no saving of image files occur here. 

## Major Tasks of Dandere2x C++

- Create vectors matching blocks between two images for Dandere2x - Python to use

- Create correction vectors fixing images for D2x-Python to use. 

### To Do list for Dandere2x C++

- Add sub processing to speed up image processing times. Right now it's single core and very slow

- Add a testing class to debug images

