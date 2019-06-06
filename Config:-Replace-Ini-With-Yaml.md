Contents:
* Replace ini with yaml discussion
* Provide support for and automated transform between yaml and json

# Replace ini with yaml

See [Cmiclab issue #189](https://cmiclab.cs.ucl.ac.uk/CMIC/NiftyNet/issues/189). Below is a summary.
Yaml is a good candidate format because it supports nesting but is very terse and human readable. Json was considered as a format, but the majority opinion was against it due to the need to close nesting. See the next section for a potential resolution to that, however.
Protobuf was also considered but no implementation appears to have been done.

The branch for this work on github is [168-migrate-configuration-files-to-yaml](https://github.com/NifTK/NiftyNet/tree/168-migrate-configuration-files-to-yaml).




