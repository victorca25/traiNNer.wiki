### Interpolation basics:

Linear interpolation is [a method to construct new data points within the range of a discrete set of known data points.](https://en.wikipedia.org/wiki/Linear_interpolation)

<p align="center">
   <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/dd/LinearInterpolation.svg/600px-LinearInterpolation.svg.png" height="300">
</p>

This method allows estimating intermediate values between two known points, assuming there's a straight line between the two known points. A coefficient "alpha", with a range from 0 to 1, is used to determine how close the estimated point should be to either one of the known points, which can be formulated as: <small>interpolation = (1 - alpha) * A + alpha * B</small>, where a higher value of alpha makes the interpolation closer to B and smaller values closer to A.

In regards to machine learning models, it has been [tested](https://xinntao.github.io/projects/DNI) that it's possible to consider models as if they exist in a Euclidean space and the filter's weight can be interpolated to obtain intermediate values, linearly combining the transformations that both models produce.

In order for two models to be compatible for interpolation, they have to belong to the same "family tree", so that their filters positions are correlated. A simple way to achieve this is to use models that were trained using the same pretrained model or are derivates of the same pretrained model.

The original author of ESRGAN and DNI demonstrated this capability by interpolating the PSNR pretrained model (which is not perceptually good, but results in smooth images) with the ESRGAN resulting models that have more details but sometimes is excessive to control a balance in the resulting images, instead of interpolating the resulting images from both models, giving much better results. 

The authors continued exploring the capabilities of linearly interpolating models of different architectures in their new paper "DNI" (CVPR19): Deep Network Interpolation for Continuous Imagery Effect Transition with very interesting results and examples. A script for interpolation can be found in the [net_interp.py](https://github.com/victorca25/traiNNer/blob/master/codes/scripts/net_interp.py) file, but a new version with more options will be committed at a later time. This is an alternative to create new models without additional training and also to create pretrained models for easier fine tuning.

<p align="center">
   <img src="https://xinntao.github.io/projects/DNI_src/teaser.jpg" height="300">
</p>

Additionally, it is possible to combine more than two models with varying alpha coefficients in every case allowing to explore the parameter space with different models for fine-tuning. A simple way to average all models within a directory is using the script at [dir_interp.py](https://github.com/victorca25/traiNNer/blob/master/codes/scripts/dir_interp.py).

Lastly, random splicing of models' filters is being explored to introduce random mutations to models, using [net_splice.py](https://github.com/victorca25/traiNNer/blob/master/codes/scripts/net_splice.py).

### ESRGAN in different scales:

In order to facilitate model interpolations at any scale (and between any scale, more on that later), I transformed the original ESRGAN model at 1x, 2x, 8x and 16x scales so they can be used as pretrained model for any of those scales, instead of starting from scratch AND will be compatible to interpolate with other models. I have run a small training session (1k iterations with 65k images), because the final upscale layers have to set in (adjust) at the new scale, but 99.9% of the model is the same as basic ESRGAN. 

As has been mentioned before, an important advantage of using a pretrained model instead of starting from scratch is that the task will become only finetuning, so it will require less time/images to train. As some have also tested/show, higher scales are much more difficult for the model to learn, so even a model converted from ESRGAN struggles with those scales, but at least it's closer to the objective than doing it from scratch. 1x and 2x could be used as is, but it's better if finetuned. 8x and 16x do need further finetuning.

For reference, the PSNR for each scale after those 1k iterations was:
* [1xESRGAN](https://mega.nz/#!D940CAKR!-BAx7tSj1CgeopGkaMW31VuPsC3hvNBL35TEVAj4LIo): 3.7473e+01
* [2xESRGAN](https://mega.nz/#!vtgSWKQT!K7Asn2zKe4N70R2aV89KEMTKhH3aiyGAAiuQDJF09qs): 3.0915e+01
* [4xESRGAN](https://mega.nz/#!uhAVEaAA!qfwIQ44Ba3rXMAb2-M3aM3zFBCwzmyQ64IO_0O-csJE) 2.2552e+01 (for reference, same conditions as the other scales, 1k iterations)
* [8xESRGAN](https://mega.nz/#!6kwQiCCS!v2uN8R44vVrlzmSqffGaCnzgogkPhhl67myJbuG45SA): 1.5312e+01
* [16xESRGAN](https://mega.nz/#!btwEXAoI!nNxWI89OdQCEkcRoPEFwj6GoFN8uzZyZFaCn1wbhzKY): 1.1691e+01