* [How to install the latest version of NiftyNet with `pip` (a package manager for Python packages)?](#how-to-install-the-latest-version-of-niftynet-with-pip-a-package-manager-for-python-packages)
* [How to export the meta-graph as a file after training a model?](#how-to-export-the-meta-graph-as-a-file-after-training-a-model)
* [What are the configuration parameters -- `spatial_window_size`, `volume_padding_size`, `border`, `loss_border`, and their interactions?](#what-are-the-configuration-parameters----spatial_window_size-volume_padding_size-border-loss_border-and-their-interactions)
* [How to do cross-validation experiments?](#how-to-do-cross-validation-experiments)
* [How to finetune a model downloaded from the model zoo?](#how-to-finetune-a-model-downloaded-from-the-model-zoo)
* [Does the augmentation layer increase the number of training samples?](#does-the-augmentation-layer-increase-the-number-of-training-samples)
* [Error message: indices are out-of-bounds w.r.t. dense side with broadcasted shape when training](#error-message-indices-are-out-of-bounds-wrt-dense-side-with-broadcasted-shape-when-training)
* [After the inference is done on the image, what's a good way of accessing the numpy version of the image?](#after-the-inference-is-done-on-the-image-whats-a-good-way-of-accessing-the-numpy-version-of-the-image)
* [Is gradient checkpoiting supported by NiftyNet?](#using-niftynet-with-gradient-checkpointing)
* [`The NiftyNetExamples server is not running` error?](#connection-error-when-accessing-the-model-zoo)

#### How to install the latest version of NiftyNet with `pip` (a package manager for Python packages)?
The latest version is available at [the `dev` branch](https://github.com/NifTK/NiftyNet/tree/dev) of the GitHub repository.
This could be installed with `pip` commands:
```bash
pip install -r https://raw.githubusercontent.com/NifTK/NiftyNet/dev/requirements-gpu.txt
pip install git+https://github.com/NifTK/NiftyNet.git
```
You could also install the optional dependencies:
```bash
pip install scikit-image
pip install SimpleITK
```
To verify the installation,`net_run --version` should return a version string`NiftyNet version x.x.x+xxxx`.

#### How to export the meta-graph as a file after training a model?
The meta-graph can be exported by adding a `tf.train.export_meta_graph` command after session initialisation
https://github.com/NifTK/NiftyNet/blob/v0.3.0/niftynet/engine/application_driver.py#L402
and running `net_segment inference ...`
(See also: https://www.tensorflow.org/api_guides/python/meta_graph).

Note that if you run the network inside of NiftyNet, the meta file is not needed since NiftyNet recreates the graph in Python code. If you are aiming to run the network outside of NiftyNet, the meta file exported should let you do that, but you will need to be careful to feed data that matches the preprocessing done by NiftyNet.


#### What are the configuration parameters -- `spatial_window_size`, `volume_padding_size`, `border`, `loss_border`, and their interactions?
Please see:
* https://niftynet.readthedocs.io/en/dev/window_sizes.html
* https://gist.github.com/fepegar/1fb865494cb44ac043c3189ec415d411


#### How to do cross-validation experiments?
An example is presented at https://github.com/NifTK/NiftyNet/issues/110.


#### How to finetune a model downloaded from the model zoo?


#### Does the augmentation layer increase the number of training samples?
All random augmentation layers will be applied to each of the original samples, without generating new ones.  The number of training samples is always "batch_size x number of iterations x num_gpus".
Please see the demo of visualising the augmented samples:
https://github.com/NifTK/NiftyNet/blob/dev/demos/unet/U-Net_Demo.ipynb.


#### Error message: indices are out-of-bounds w.r.t. dense side with broadcasted shape when training
https://github.com/NifTK/NiftyNet/issues/8

#### After the inference is done on the image, what's a good way of accessing the Numpy version of the image?
It's in NIfTI format, one option would be using NiBabel (http://nipy.org/nibabel/nibabel_images.html#getting-the-image-data-the-easy-way):
```python
import nibabel
numpy_array = nibabel.load_data('image.nii.gz').get_data()
```
Shape of `numpy_array` is [width, height, depth, time, num_channels].

#### Using NiftyNet with Gradient Checkpointing

Integration of OpenAI's gradient checkpointing in NiftyNet was attempted twice (once here: [NiftyNet CMIClab repo](https://cmiclab.cs.ucl.ac.uk/CMIC/NiftyNet/blob/6c22f6cfd497b1c69e655738bc82e45f657679b9/niftynet/utilities/memory_saving_gradients.py), and again here: [NiftyNet fork](https://github.com/tvercaut/NiftyNet/commit/aac181f27c21ee87ebf51169cf6fb937f73cb7ad)). While it is technically possible, i.e., it's easy to find a suitable hook for monkey patching the gradient functions, the gradient checkpointing code is compatible with the version of Tensorflow used by NiftyNet, etc., none of the NiftyNet networks that were tested were amenable for automatic checkpoint extraction with gradient-checkpointing's memory-saving gradients. When using "speed" gradients, an exception is thrown saying that the operations that were identified as checkpoints lie inside a while loop.

The upshot of this is, unless there are significant changes being made to the gradient-checkpointing code, there is no point in trying this again.

#### Connection error when accessing the model zoo
Potentially this is related to SSL certification
https://stackoverflow.com/a/42334357

If you're using conda, 
could try running `conda config --set ssl_verify false`.
***