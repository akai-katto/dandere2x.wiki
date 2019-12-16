Dandere2x primarily works via matching blocks between images, mostly through I-Frame and P-Frame compression.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/6/64/I_P_and_B_frames.svg/1920px-I_P_and_B_frames.svg.png)

## Block Size

Block size refers to how big blocks should be in compression. In the image above, the block for the 'i-frame' is 3x1 pacman-balls in size, while the furthest right 'i-frame' is 1x1 pacman-balls in size.

For dandere2x, block sizes are dictated in pixels. The smaller the block size, the better results, but the exponentially gets slower the smaller it gets. The larger the block size, the worse the results, but is generally much faster.

![Black Box: 30x30 block. Red Box: 60x60 block](https://i.imgur.com/KpCgRmw.png)

Black box: 30x30 block in a 1080p image.
Red Box: 60x60 block in a 1080p image.

The way Dandere2x works, the smaller the block size, the slower the process takes. This stems from the fact that 'bleeded pixels' are added to compensate for the neural network creating a bleeding effect. The developer **highly** recommends the block size does not go below 15, and keeps it at 20 himself. 

