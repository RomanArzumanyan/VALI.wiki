Hello world.

In this short article let's take a look on common pixel formats as they are handled by codecs and tensors as they are consumed by NN.

### What your NN would like to take as input
Most probably, it's an RGB picture. Why so ? Because it's dense tensor (multi-dimensional array). \
Easy to get with PIL, OpenCV and many other libs, easy to visualise. \
Without delving too deep into data joggling abyss, it's safe to say that there are 2 kinds of RGB pictures:
* Packed (interleaved) RGB. R, G and B components of each pixel are adjacent in memory.
* Planar RGB. All R components are adjacent to each other, so do G and B components.

As shown by matplotlib, packed RGB is your normal picture:

![output_packed](https://github.com/user-attachments/assets/a8112b8a-e896-4a50-8ac1-4d5eb75dd545)

However, matplotlib can't render planar RGB, but we can see the planes stacked as series of RGB images

![output](https://github.com/user-attachments/assets/db769d7b-6133-4e56-a114-bad31a0fe93a)


