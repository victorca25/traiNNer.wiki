

### ESRGAN in different scales:

In order to facilitate model interpolations at any scale (and between any scale, more on that later), I transformed the original ESRGAN model at 1x, 2x, 8x and 16x scales so they can be used as pretrained model for any of those scales, instead of starting from scratch AND will be compatible to interpolate with other models. I have run a small training session (1k iterations with 65k images), because the final upscale layers have to set in (adjust) at the new scale, but 99.9% of the model is the same as basic ESRGAN. 

As has been mentioned before, an important advantage of using a pretrained model instead of starting from scratch is that the task will become only finetuning, so it will require less time/images to train. As some have also tested/show, higher scales are much more difficult for the model to learn, so even a model converted from ESRGAN struggles with those scales, but at least it's closer to the objective than doing it from scratch. 1x and 2x could be used as is, but it's better if finetuned. 8x and 16x do need further finetuning.

If anyone's interested, the PSNR for each scale after those 1k iterations was:
* [1xESRGAN](https://mega.nz/#!D940CAKR!-BAx7tSj1CgeopGkaMW31VuPsC3hvNBL35TEVAj4LIo): 3.7473e+01
* [2xESRGAN](https://mega.nz/#!vtgSWKQT!K7Asn2zKe4N70R2aV89KEMTKhH3aiyGAAiuQDJF09qs): 3.0915e+01
* [4xESRGAN](https://mega.nz/#!uhAVEaAA!qfwIQ44Ba3rXMAb2-M3aM3zFBCwzmyQ64IO_0O-csJE) 2.2552e+01 (for reference, same conditions as the other scales, 1k iterations)
* [8xESRGAN](https://mega.nz/#!6kwQiCCS!v2uN8R44vVrlzmSqffGaCnzgogkPhhl67myJbuG45SA): 1.5312e+01
* [16xESRGAN](https://mega.nz/#!btwEXAoI!nNxWI89OdQCEkcRoPEFwj6GoFN8uzZyZFaCn1wbhzKY): 1.1691e+01