Allow users to define network configs through references to section-specific configs. This means that a user can create a config file for specific data sources, for example, and swap between sources by changing a single line.

Example:

### Before
_application_config.ini_
```
[image_input]
path_to_search = /a/long/path
filename_contains = t2
filename_not_contains = ._
spatial_window_size = (64, 64, 32)

[NETWORK]
name=vae
decay = 1e-7
reg_type = L2
batch_size = 50
normalisation = False
whitening = False

[TRAIN]
...

[INFERENCE]
...
```

### After
_application_config.ini_
```
[image_input]
config=image_dataset_x.ini

[NETWORK]
name=vae
decay = 1e-7
reg_type = L2
batch_size = 50
normalisation = False
whitening = False

[TRAIN]
...

[INFERENCE]
...
```
_image_dataset_x.ini_
```
path_to_search = /a/long/path
filename_contains = t2
filename_not_contains = ._
spatial_window_size = (64, 64, 32)
```

This work appears to have been done, at least in part, as part of [168-migrate-configuration-files-to-yaml](https://github.com/NifTK/NiftyNet/tree/168-migrate-configuration-files-to-yaml). _I'm not sure as of writing this page whether this branch extends that functionality to ini files, as in the above examples._

