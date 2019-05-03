# Abstract:


Currently, Video2x / Dandere2x upscales a video frame by frame, and at the end of runtime, merges them back into a video. In this post, I propose a makeshift idea on how to decrease the runtime while increasing hard-drive space.


# Method:

Rather than creating the video all in one go, have FFMPEG compress the frames during runtime into 240-frame video segments. Let N be the number of frames of a total of video, in the end, we'll result in N / 240 videos.

Rather than processing all N frames at the end, one just needs to concatenate N / 240 videos into one file.

# Advantages / Disadvantages


# Advantages

- The main advantage I can postulate is a decrease in hard-drive space during runtime. After a set of 240 frames is compressed into a file, those 240 frames can be deleted.

- Faster overall runtime

# Disadvantages

- Potentially larger file sizes for output video, but tbh I can't imagine it to be much. Worst-case upper bound in space loss when compared to doing it in one run is the equivalent of adding 1 keyframe every 240 frames. 

- Re-iterating, worst case for an increase in file size is N / 240 keyframes. 
