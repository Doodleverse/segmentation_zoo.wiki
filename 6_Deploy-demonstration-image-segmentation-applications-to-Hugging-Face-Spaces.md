The demo app is live [here](https://huggingface.co/spaces/dbuscombe/SandyCoins)

### Build the model for deployment
The basic recipe for building a model for deployment is to first define it programmatically

```
model =  custom_resunet((TARGET_SIZE[0], TARGET_SIZE[1], N_DATA_BANDS),
                         FILTERS,
                         nclasses=[NCLASSES+1 if NCLASSES==1 else NCLASSES][0],
                         kernel_size=(KERNEL,KERNEL),
                         strides=STRIDE,
                         dropout=DROPOUT,#0.1,
                         dropout_change_per_layer=DROPOUT_CHANGE_PER_LAYER,#0.0,
                         dropout_type=DROPOUT_TYPE,#"standard",
                         use_dropout_on_upsampling=USE_DROPOUT_ON_UPSAMPLING,#False,
                         )
```

then compile with no custom metrics or loss functions

```
model.compile(optimizer = 'adam', loss = tf.keras.losses.CategoricalCrossentropy())
```

then add the trained model weights from h5 file

```
model.load_weights(weights)
```

and finally save the model in `.pb` format

```
model.save('saved_model')
```

### Create a Hugging Face account and create a new Space
Create a free account on [Hugging Face](https://huggingface.co/), and create a new Space for your app.


### Create the `app.py` using Gradio

Imports:

```
import gradio as gr
import numpy as np
import tensorflow as tf
import matplotlib.pyplot as plt
from skimage.transform import resize
```

Utility functions from Zoo are needed, to rescale the image, and make a color label image

```
#from SegZoo
def standardize(img):
    #standardization using adjusted standard deviation

    N = np.shape(img)[0] * np.shape(img)[1]
    s = np.maximum(np.std(img), 1.0/np.sqrt(N))
    m = np.mean(img)
    img = (img - m) / s
    del m, s, N
    #
    if np.ndim(img)==2:
        img = np.dstack((img,img,img))
    return img


def fromhex(n):
    """hexadecimal to integer"""
    return int(n, base=16)

def label_to_colors(
    img,
    mask,
    alpha,  # =128,
    colormap,  # =class_label_colormap, #px.colors.qualitative.G10,
    color_class_offset,  # =0,
    do_alpha,  # =True
):
    """
    Take MxN matrix containing integers representing labels and return an MxNx4
    matrix where each label has been replaced by a color looked up in colormap.
    colormap entries must be strings like plotly.express style colormaps.
    alpha is the value of the 4th channel
    color_class_offset allows adding a value to the color class index to force
    use of a particular range of colors in the colormap. This is useful for
    example if 0 means 'no class' but we want the color of class 1 to be
    colormap[0].
    """

    colormap = [
        tuple([fromhex(h[s : s + 2]) for s in range(0, len(h), 2)])
        for h in [c.replace("#", "") for c in colormap]
    ]

    cimg = np.zeros(img.shape[:2] + (3,), dtype="uint8")
    minc = np.min(img)
    maxc = np.max(img)

    for c in range(minc, maxc + 1):
        cimg[img == c] = colormap[(c + color_class_offset) % len(colormap)]

    cimg[mask == 1] = (0, 0, 0)

    if do_alpha is True:
        return np.concatenate(
            (cimg, alpha * np.ones(img.shape[:2] + (1,), dtype="uint8")), axis=2
        )
    else:
        return cimg
```

These are the commands for loading and compiling the model

```
#load model
filepath = './saved_model'
model = tf.keras.models.load_model(filepath, compile = True)
model.compile
```

```
#segmentation
def segment(input_img):

    # get input image dims
    w = input_img.shape[0]
    h = input_img.shape[1]      

    # standardize and resize for model
    img = standardize(input_img)
    img = resize(img, (768, 768), preserve_range=True, clip=True) 
    img = np.expand_dims(img,axis=0)

    # get model prediction, squeeze, and resize to original dimensions
    est_label = model.predict(img)
    pred = np.squeeze(est_label, axis=0)
    pred = resize(pred, (w, h), preserve_range=True, clip=True)

    # use argmax for integer label
    mask = np.argmax(pred,-1)
    
    class_label_colormap = [
        "#3366CC",
        "#DC3912"
    ]

    # make a color overlay
    color_label = label_to_colors(
        mask,
        input_img[:, :, 0] == 0,
        alpha=128,
        colormap=class_label_colormap,
        color_class_offset=0,
        do_alpha=False,
    )
    
    #overlay plot
    plt.imshow(input_img,cmap='gray')
    plt.imshow(color_label, alpha=0.4)
    plt.axis("off")
    plt.margins(x=0, y=0)
    return plt 
```

The app is built simply by defining a title and description

```
title = "Find coins in images of sand!" 
description = "This model segments beach sediment imagery into two classes: a) background, and b) coin" 
```
   
... creating a list of examples, then passing all arguments to the `gr.Interface` function
 
```
examples = [['examples/20190828_152930.jpg'],['examples/20191010_135020.jpg']] 
Segapp = gr.Interface(segment, gr.inputs.Image(), "image", title = title, description = description, examples=examples)

Segapp.launch()
```

### Organize files

1. Add requirements.txt file to the root directory

```
tensorflow
numpy
matplotlib
scikit-image
```

2. Add example imagery to a folder called `examples`

3. Add your model folder called `saved_model` that contains `.pb` file, as well as `variables` and `assets` folders. Note that `assets` may be empty


### Deploy to Hugging Face Spaces

[Git LFS](https://git-lfs.github.com/) is used for model and example imagery, then you add, commit and push as normal

```
git lfs track ".\examples\*.*"
git lfs track ".\saved_model\*.*"
git add .
git commit -m "msg"
git push
```
