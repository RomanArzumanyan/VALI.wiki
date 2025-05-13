Hello world.

In this short article let's take a look on common pixel formats as they are handled by codecs and tensors as they are consumed by NN.

### What your NN would like to take
Most probably, it's an RGB picture. Why so? Because it's dense tensor (multi-dimensional array). \
Easy to get with PIL, OpenCV and many other libs, easy to visualise. \
Without delving too deep into data joggling abyss, it's safe to say that there are 2 kinds of RGB pictures:
* Packed (interleaved) RGB. R, G and B components of each pixel are adjacent in memory.
* Planar RGB. All R components are adjacent to each other, so do G and B components.

As shown by matplotlib, packed RGB is your normal picture:

![output_packed](https://github.com/user-attachments/assets/a8112b8a-e896-4a50-8ac1-4d5eb75dd545)

Because every single pixel is stored in memory contiguously and tensor is dense (no empty spaces), a tensor shape for your 1280x720 RGB picture will be `[720, 1280, 3]`. You may think of it as "720 rows are stored one after another; 1280 pixels in every row; 3 components in every pixel".

However, matplotlib can't render planar RGB, but we can see the planes stacked as series of RGB images

![output](https://github.com/user-attachments/assets/db769d7b-6133-4e56-a114-bad31a0fe93a)

For 1280x720 planar RGB picture, tensor shape will be `[3, 720, 1280]'`. An easy way to understand is "there are 3 separate black-and-white channels, 720 rows each, 1280 pixels components in every row". So the R component of the very 1st pixel is exactly `1280x720` array elements away from B component of the same very first pixel.

Hope that helps !

### What your Codec likes to give
Most probably, it's YUV420 or NV12. Why so? Because of human vision peculiarities. \
That's quite a story to tell, so let's just take it for granted. Most videos are encoded in YUV420. \
NV12 is the same story, the only difference is the way U and V values are put in memory.

What does `YUV420` and `NV12` even mean ? Let's find out.