> * **Q:** How to install the latest version of NiftyNet with `pip` (a package manager for Python packages)?

**A:** The latest version is available at [the `dev` branch](https://github.com/NifTK/NiftyNet/tree/dev) of the GitHub repository.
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
To verify the installation,`net_run --version` should return a version string`NiftyNet version 0.3.0+xxxx`.

> * **Q:** How to export the meta-graph as a file after training a model?

> * **Q:** What are the configuration parameters -- `spatial_window_size`, `volume_padding_size`, `border`, `loss_border`, and their interactions?

> * **Q:** How to do cross-validation experiments with NiftyNet?

> * **Q:** How to finetune a model downloaded from the model zoo?