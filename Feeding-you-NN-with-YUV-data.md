### More YUV and RGB goodness
Hello world,

[Here](https://github.com/RomanArzumanyan/VALI/wiki/Pixels-and-tensors) we have discovered that `YUV444` and Planar RGB are basically interchangeable. \
A logical next step would be to pass `YUV444` image into the NN. \
However, most NN are trained on RGB data so there's a chance of performance regression if fed with `YUV444`. \
And we don't want to re-train our NN. We just don't. 

Luckily, conversion from YUV to RGB is a simple matrix multiplication, amenable for most SIMD machines. \
A simple solution would be to add extra nodes to NN graph which does the conversion.

So this short article is about how to tinker your existing NN making it capable of working with YUV inputs. \
Our weapon of choice is ONNX format, because it has all sorts of tools suitable for that purpose. \
Ready? Let's go:
* Nice and simple `densenet` ONNX NN is used as a vehicle.
* Extra nodes will be added to the ONNX graph for a YUV to RGB conversion.

### Borderline ONNX misuse to do the color conversion

For the sake of simplicity, we will assume that input conversion will be done using SDTV BT.470 conversion parameters. \
Please take a look at this [Wikipedia article](https://en.wikipedia.org/wiki/Y%E2%80%B2UV) for more information. \
Long story short, we need to multiply our `YUV` 3-component vector on matrix following this formula: \
![matmul](https://github.com/user-attachments/assets/6e00c050-a2c4-48c8-943c-430fb4f4322c)

This can be done with the help of `MatMul` operator. \
We will also need to normalize to the `[0.0; 1.0]` range which can be done by dividing the conversion matrix over `255.0`. \
Then we clip with the help of `Clip` operator.

Our simple colorspace conversion NN may look like this:
 
![yuv444_to_rgb_opset21 onnx_20250513_164630](https://github.com/user-attachments/assets/5a8a13af-93be-47c8-99a0-64741b7e11c7)

`3x50176` input tensor is our reshaped 224x224 `YUV444` picture. Indeed, one may reshape `[3,224,224]` to `[3,50176]`. \
Little `3x3` matrix is the colorspace conversion coefficients matrix.
`Clip` node just clamps everything to `[0.0; 1.0]` range. \
It's as simple as that.

### Let's tinker with actual NN

Now we know how to do the color conversion wrong way. Let's put this knowledge to action. \
We can edit our densenet NN with the help of https://github.com/ZhangGe6/onnx-modifier which is handy GUI tool.

Top of original densenet looks like this:

![image](https://github.com/user-attachments/assets/3b42512f-864c-41dc-aff8-6d21ace4e033)

We only need to append our little colorspace conversion graph to the original densenet:

![image](https://github.com/user-attachments/assets/8210e6c8-ae96-4cb9-92ad-d6aff596163d)

And voila, we are ready to go. \
Let's run it and see what does densenet thinks of our image:

![output_packed](https://github.com/user-attachments/assets/96a6fa4b-616d-4943-9b70-22abb3ac7f5a)

```
('WEIMARANER\n', 11.130001)
('LABRADOR RETRIEVER\n', 8.209816)
('BEDLINGTON TERRIER\n', 7.3922753)
```

Not exactly a Weimaraner, but close enough. Paws are just a bit shorter. \
Just to make sure we didn't brake anything, here are the results of original densenet on RGB data:
```
('WEIMARANER\n', 9.160717)
('HIPPOPOTAMUS\n', 7.9128213)
('MEXICAN HAIRLESS\n', 7.8349257)
```
