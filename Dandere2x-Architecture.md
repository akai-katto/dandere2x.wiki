Dandere2x is essentially a very primate compression algorithm built around different constraints.

## Dandere2x 

### Compression (Codecs such a 265 or AV1)

- Bandwidth / space is limited

- Encoding time not as relevant 

### Waifu2x Optimization (Dandere2x) 

- Bandwidth / space is not limited

- Encoding / Processing time must be faster than strictly using waifu2x





# Dandere2x - Python

## General Description

Dandere2x - python is much simpler to operate than Dandere2xC++.

Where as Dandere2x C++ does the cost intensive functions, such as matching blocks and preforming corrections, Dandere2x Python is a software that does all the other managing, such as stitching images together, saving images, extracting files, etc.


# Dandere2x - C++

## General Description

The cost intensive functions within Dandere2x happen within the C++ module. Matching blocks, preforming corrections are very intensive tasks, and thus needs to be done in a more cost-sensitive language than Python.

