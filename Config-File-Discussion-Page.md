# Introduction

This page documents the various thoughts on improving NiftyNet configuration files. This work has been done over a couple of stages and is spread across various issues in various repositories, so this page is an attempt to pull all thinking together into one place to create concrete issues for implementation.

## Sources

Ini file design has been driven by two phases of thinking:
 * Work done to consider a move across to YAML, between January and July 2018
 * Work done during the NiftyNet hackathon in June, 2019

### 2018
The main issue for the January 2018 work is documented in issue [#166](../issues/166). It is documented across issues in this repository and in the [cmiclab niftynet repository issues](https://cmiclab.cs.ucl.ac.uk/CMIC/NiftyNet/issues). As such, this page is gathering all the thinking together from the various issues to this section of the wiki.

### 2019
A number of feature points were considered for the NiftyNet hackathon held in June 2019 that could benefit from modifications to the config file format. These are discussed below and referenced by corresponding issues **(TBA)**.

## Discussion Points
 * [Replace ini with yaml](https://github.com/NifTK/NiftyNet/wiki/Config:-Replace-Ini-With-Yaml)
   * Potentially provide mapping between yaml and json with automated conversion
 * [Section-based config files](https://github.com/NifTK/NiftyNet/wiki/Config:-Section-Based-Config-Files)
 * [Config file refactors](https://github.com/NifTK/NiftyNet/wiki/Config-File-Refactors)
   * Move input-specific network fields to inputs
   * Add explicit input groups
