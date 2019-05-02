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



# Dandere2x Architecture - C++

## General Description

The cost of intensive functions within Dandere2x happen within the C++ module. Matching blocks, performing corrections are very intensive tasks, and thus needs to be done in a more cost-sensitive language than Python. It's worth noting that only image PROCESSING happens within c++, no saving of image files occur here. 

## Major Tasks of Dandere2x C++

- Create vectors matching blocks between two images for Dandere2x - Python to use

- Create correction vectors fixing images for D2x-Python to use. 

### To Do list for Dandere2x C++

- Add sub processing to speed up image processing times. Right now it's single core and very slow

- Add a testing class to debug images



# Run-time Description

## Driver.h

Most of the stuff happens within Driver.h. The goal of driver is

1) Handle the resume case (if the run-type is a resume, specifically change the files needed to resume)

2) Create a series of vectors for every image in a video


#### Resume Case

If we're resuming a Dandere2xCpp run, at the resume case, we just treat the file as a 'P' frame, meaning everything will get redrawn. Essentially, it's like starting a new run, except the resume frame is the first image.


#### Nested For Loop

0) Load the next image 

1) Create a series of strings that will be the output files for whatever is produced.

2) Process the image using 'PFrame' and 'Corrections' (see these specific documentation), thus creating a series of vectors in the form of a text file .

3) Check if the created image using 'PFrame' and 'Corrections' meets the minimum MSE requirement.

3.1) If the image is too good, decrease the tolerance 

3.2) If the image is too bad, increase the tolerance, and recompute the current frame.


4) If the image is good enough to be accepted, save the vectors to a text file. Assign the next image as the current image, and preform the next iteration of the loop. 


## PFrame.h

PFrame accepts image1 and image2, and after is called, modifies the contents of image2. The goal of PFrame is to best create image2 using parts of image1.


#### void run()

1) First we check if the PSNR between the two images is acceptable. Generally, if the PSNR is really low (meaning bad), then it's not worth trying to conduct a block match on.

2) If the PSNR is acceptable, conduct a block match on every block in frame2, looking for the best block within frame1.

3) If the block is acceptable, add it to the list of matched blocks.

4) Count how many blocks did not get matched. If we're missing a lot of blocks, (which means we have to redraw those blocks), if those missing blocks are too high, simply redraw the image, rather than trying to piece it together.

5) Draw over image2 using the blocks matched in image1.

#### void save()


1) What we need to save is a) The list of vectors matching the blocks, b) The blocks that never found a match in frame1. 


2) Call 'Difference.h', which will compute the location of the missing blocks, and put them into a series of vectors for Dandere2x Python to use.


## Differences.h 

(This is legacy code for me right now, I want to re-write it in the future)

If we can create image2 using parts of image1, we need to know what parts did **NOT** get matched. For example, the missing parts in this image are black: https://i.imgur.com/9Lo3AnY.jpg

Differences seeks to identify these missing parts, and create a series of vectors into this: https://i.imgur.com/WwAwkz9.jpg


We do this by

a) Creating a fake,empty image (we use booleans for speed)

b) Using the vectors, drawing 'true' over all the pixels that did get matched

c) All the pixels in the image that remain are 'false', i.e ones did not get drawn.

Once we know all the missing pixels, we can roughly determine the size of the 'differences' image, i.e the image that will be used to fill in the missing gaps. 

We do this by putting all the blocks into 'Difference Blocks'


## DifferenceBlocks.h

< incomplete >

The name is pretty boring. It's blocks produced by differences. 






