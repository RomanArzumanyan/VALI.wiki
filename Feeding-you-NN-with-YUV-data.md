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




