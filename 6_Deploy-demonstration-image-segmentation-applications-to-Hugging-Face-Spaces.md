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
from doodleverse_utils.prediction_imports import *
from doodleverse_utils.imports import *
```

These are the commands for loading and compiling the model

```
#load model
filepath = './saved_model'
model = tf.keras.models.load_model(filepath, compile = True)
model.compile
```

We use test-time augmentation consisting of 4 image transformations. Otsu thresholding is also used, with a small bias to ensure liberal coin identification

```
def segment(input_img, dims=(768, 768)):

    w = input_img.shape[0]
    h = input_img.shape[1]       
    img = standardize(input_img)
    
    img = resize(img, dims, preserve_range=True, clip=True) 
    img = np.expand_dims(img,axis=0)
    
    est_label = model.predict(img) 

   
    #Test Time Augmentation
    est_label2 = np.flipud(model.predict((np.flipud(img)), batch_size=1))
    est_label3 = np.fliplr(model.predict((np.fliplr(img)), batch_size=1))
    est_label4 = np.flipud(np.fliplr(model.predict((np.flipud(np.fliplr(img))))))

    #soft voting - sum the softmax scores to return the new TTA estimated softmax scores
    est_label = est_label + est_label2 + est_label3 + est_label4
    est_label /= 4
    
    pred = np.squeeze(est_label, axis=0)
    pred = resize(pred, (w, h), preserve_range=True, clip=True)
    
    bias=.1
    thres_land = threshold_otsu(pred[:,:,1])-bias
    print("Land threshold: %f" % (thres_land))
    mask = (pred[:,:,1]>=thres_land).astype('uint8')

    #pred = np.squeeze(est_label, axis=0)
    #pred = resize(pred, (w, h), preserve_range=True, clip=True)
    #mask = np.argmax(pred,-1)

   
    class_label_colormap = [
        "#3366CC",
        "#DC3912",
        "#FF9900",
        "#109618",
        "#990099",
        "#0099C6",
        "#DD4477",
        "#66AA00",
        "#B82E2E",
        "#316395",
    ]
    
    # add classes
    class_label_colormap = class_label_colormap[:2]

    color_label = label_to_colors(
        mask,
        input_img[:, :, 0] == 0,
        alpha=128,
        colormap=class_label_colormap,
        color_class_offset=0,
        do_alpha=False,
    )
    
    #overlay plot
    #plt.figure(figsize=(8,8))
    plt.clf()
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
   
... creating a list of examples, create multiple outputs and a single input, then passing all arguments to the `gr.Interface` function
 
```
examples = [['examples/20190828_152930.jpg'],['examples/20191010_135020.jpg']] 

inp = gr.inputs.Image()
out1 = gr.outputs.Image(type='numpy')
out2 = gr.outputs.Plot(type='matplotlib')

Segapp = gr.Interface(segment, inp, [out1, out2], title = title, description = description, examples=examples, theme="grass", flagging_options=["bad", "ok", "good", "perfect"])

Segapp.launch()
```

### Organize files

1. Add requirements.txt file to the root directory, including our very own [doodleverse_utils](https://pypi.org/project/doodleverse-utils/) package

```
tensorflow
numpy
matplotlib
scikit-image
doodleverse_utils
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
