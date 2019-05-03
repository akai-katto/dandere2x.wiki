# Abstract:


Currently, Video2x / Dandere2x upscales a video frame by frame, and at the end of runtime, encodes the frames into a video using FFMPEG. In this post, I propose a makeshift solution on how to decrease the over-all runtime, decreasing hard-drive usage during runtime, but potentially increasing the resulting video's filesize. 


# Method:

Rather than encoding a video all in one go, have FFMPEG compress the frames during runtime into 240-frame video segments. Let N be the number of frames of a total of video, and at the end, we'll result in N / 240 videos. At the end of runtime, all N / 240 video files are concatenated into one video file. 

# Advantages / Disadvantages


## Advantages

- Faster overall runtime (for GPU users) as much of AI super-scaling is waiting for the GPU to process a frame, the downtime can be spent by the CPU processing the frames.  

- (optional ) A decrease in hard-drive usage during runtime, as once a set of 240 frames is compressed into a video, the processed frames *can* be deleted.


## Disadvantages

- Potentially larger file sizes for output video, but tbh I can't imagine it to be much. Worst-case upper bound in space loss when compared one continuous video is the equivalent of adding 1 keyframe every 240 frames. Re-iterating, worst case for an increase in file size is N / 240 keyframes. 
