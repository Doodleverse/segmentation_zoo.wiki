
<!-- ## :eight_spoked_asterisk: Models -->

## :floppy_disk: Contribute!
We welcome model contributions!!

1. Please open a new discussion [Discussion tab](https://github.com/Doodleverse/segmentation_zoo/discussions) and tell us about your model, and the data it is based upon. You must be willing to publish your model on Zenodo and ideally, you would be willing to also publish the imagery the model was based upon. For example, the [coin model](https://zenodo.org/record/6229579#.YkornzxlDJk) is based on [published label data](https://zenodo.org/record/6232246#.YkorszxlDJk). This is to ensure transparency and reproducibility.

2. Once we at Zoo HQ give you the ok, head to [Zenodo](https://zenodo.org/deposit) and hit the 'new upload' button. You must upload only zipped folders. There should be one zipped folder named 'data_sample.zip' that contains sample imagery, as well as one or more zipped folders containing models. Each model consists of 3 files: a) the 'fullmodel.h5' file created by `gym/train_model.py`, b) the config file that made the model, and c) and model card (metadata) file in json format. See [this page](https://github.com/Doodleverse/segmentation_zoo/wiki/Folder-organization) for more information, as well as the provided model card files.

3. Please model your Zenodo release as closely as possible to those already part of the Doodleverse. We are particular and may ask you to redo if something is not right. Thank you. When finished, please submit a PR, adding your model to the list of available models in both [select_model_and_batch_process_folder.py](https://github.com/Doodleverse/segmentation_zoo/blob/main/scripts/select_model_and_batch_process_folder.py) and [download_sample_data.py](https://github.com/Doodleverse/segmentation_zoo/blob/main/utilities/download_sample_data.py) 

4. We will test and merge into the main repository, for all to enjoy!