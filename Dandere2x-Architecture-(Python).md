## Frame.py


#### General Description


Dandere2x requires speed, something PIL-Image struggled with. Unfortunately, I decided to resort to using the numpy library, which is very fast, to handle image processing.

#### Motivation


There's a problems of treating a numpy array like a normal image.


- Copying blocks using FOR loops is incredibly slow. Much faster to use the copy_from(..) method.

- Accessing a pixel at (x,y) image[x][y] is actually image[y][x] : \


## Major Functions


## def create_bleeded_image(self, bleed):

## def copy_block(self, frame_other, block_size, other_x, other_y, this_x, this_y):

A cost efficient method of copying a block from one image to another given a vector and two images
