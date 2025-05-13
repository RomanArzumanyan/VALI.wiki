### More YUV and RGB goodness

We have discovered that `YUV444` and Planar RGB are basically interchangeable. \
A logical next step would be to pass `YUV444` image into the NN. But it's not that simple. \
Most NN are trained on RGB data so there's a chance of performance regression if fed with `YUV444`.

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
![image](https://github.com/user-attachments/assets/4b22842f-1ea3-4a9e-9c49-d4865bd2935c)

This can be done with the help of `MatMul` operator. \
We will also need to normalize to the `[0.0; 1.0] range which can be done by simply dividing the conversion matrix over `255.0` scalar and clip to fall within the desired range. Latest operation is supported by `Clip` operator.

Our simple colorspace conversion NN may look like this:
 
![yuv444_to_rgb_opset21 onnx_20250513_164630](https://github.com/user-attachments/assets/5a8a13af-93be-47c8-99a0-64741b7e11c7)

`3x50176` input tensor is our reshaped 224x224 `YUV444` picture. Indeed, one may reshape `[3,224,224]` to `[3,50176]`. \
Little `3x3` matrix is the colorspace conversion coefficients matrix.
`Clip` node just clamps everything to `[0.0; 1.0]` range. \
It's as simple as that.

