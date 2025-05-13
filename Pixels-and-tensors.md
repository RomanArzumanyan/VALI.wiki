Hello world.

In this short article let's take a look on common pixel formats as they are handled by codecs and tensors as they are consumed by NN.

### What your NN would like to take
Most probably, it's an RGB picture. Why so? Because it's dense tensor (multi-dimensional array). \
Easy to get with PIL, OpenCV and many other libs, easy to visualise. \
Without delving too deep into data joggling abyss, it's safe to say there are 2 kinds of RGB pictures:
* Packed (interleaved) RGB. R, G and B components of each pixel are adjacent in memory.
* Planar RGB. All R components are adjacent to each other, so are G and B components.

As shown by matplotlib, packed RGB is your normal picture:

![output_packed](https://github.com/user-attachments/assets/a8112b8a-e896-4a50-8ac1-4d5eb75dd545)

Because every single pixel is stored in memory contiguously and tensor is dense (no empty spaces), a tensor shape for your 1280x720 RGB picture will be `[720, 1280, 3]`. You may think of it as "720 rows are stored one after another; 1280 pixels in every row; 3 components in every pixel".

However, matplotlib can't render planar RGB, but we can see the planes stacked as series of RGB images

![output](https://github.com/user-attachments/assets/db769d7b-6133-4e56-a114-bad31a0fe93a)

For 1280x720 planar RGB picture, tensor shape will be `[3, 720, 1280]'`. An easy way to understand is "there are 3 separate black-and-white channels, 720 rows each, 1280 pixels components in every row". So the R component of the very 1st pixel is exactly `1280x720` array elements away from B component of the same very first pixel.

Hope that helps !

### What your Codec likes to return
Most probably, it's an image in one of multiple YUV sampling formats like
* `YUV420`
* `YUV422`
* `YUV444`
* `NV12`

A good place to start is this [Wikipedia article](https://en.wikipedia.org/wiki/Chroma_subsampling)

Because of chroma subsampling, only `YUV444` can be presented as tensor.
It's shape is exactly same as that of planar RGB. For 1280x720 picture it is `[3, 720, 1280]'`. The only difference is instead of red, green and blue components, luma (Y) and chroma (U, V) components will be stored.

`YUV420` picture of same resolution can be represented as 2 tensors. First of shape `[1, 720, 1280]` and second `[2, 360, 640]`.\
`NV12` will be a bit different: `[1, 720, 1280]` plus `[360, 640, 2]` because chroma values are interleaved.\
`YUV422` may be represented as `[1, 720, 1280]` plus `[2, 720, 640]` since width is full, while height is decimated by factor of two.