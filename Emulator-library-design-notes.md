# Emulator library file format

## Introduction

GP emulators provide very fast approximations to arbitrary functions and their Jacobians and Hessians. They rely on a specific covariance function, parameterised by some hyperparameters that are to be inferred by using a training dataset of pairs of inputs and ouptuts of the model to be emulated. The process of inferring these hyperparameters usually takes time, but only needs to be done once. It is therefore convenient to save emulators into some form of file that is read into the code where they'll be run.

We use two types of emulators: single and multiple output. The former are just a mapping from a space of input parameters to a single scalar output, whereas the second emulate an output that is typically a spectrum (e.g. reflectance, radiance, etc.), but which can be decomposed into a set of orthogonal basis functions. For example, spectra from vegetation, soils or the atmosphere can usually be decomposed into a small set of basis functions using e.g. PCA. Other outputs may be decomposed by more general decomposition methods (e.g. wavelets). 

In most of the work we've done, scalar emulators often refer to an emulator that encodes an RT model for a given geometry and sensor band. A multivariate output emulator usually refers to an emulator that deals with a spectrum produced by a model. It is important to understand that one may derive a scalar emulator from a spectral emulator, just by applying a suitable band pass function, for example.

## Emulator storage requirements

Over the next few paragraphs, we'll define a few variables first

* `n_train`: the number of training samples (integer)
* `n_params`: the size of the input vector (e.g. number of parameters for the emulated model) (integer)
* `n_bands`: for spectral emulators, the number of bins used for storing the spectrum (integer)

### Scalar emulators

A GP emulator requires the training input/pairing set, as well as a series of hyperparmeters that have been elucidated during the training process. Additionally, an indication of the covariance function used might be furnished (although we just use the standard one). This sort of leads to the following storage requirements

* **X**: an `n_train` floating point vector. The matrix is dense, although it might in some cases compress reasonably well.
* **y**: an `n_train * n_params` floating point matrix. Dense.
* **hyperparams**: an `(n_params+2) ` matrix with the hyperparameters



### Spectral emulators

A spectral emulator is just a bunch of scalar emulators, with a set of basis functions that can be used to reconstruct the entire spectrum. As such, the storage requirements are

* **X**: an `n_train * n_bands` floating point matrix. The matrix is dense, although it might in some cases compress reasonably well.
* **y**: an `n_train * n_params` floating point matrix. Dense.
* **n_basis**: an integer detailing the number of basis functions
* **basis_functions**: an `n_basis * n_bands` matrix with the basis functions
* **hyperparams**: an `(n_params+2) * n_basis` matrix with the hyperparameters
* **VarExp**: a `n_basis` vector with the cumulative percentage of variance explained (this is sometimes useful)

### Relevant metadata

There are some important metadata bits of information that are required for all emulators. It is obvious that the model name is one, but it would be better to also point to an URL that describes the model setup (you can be quite specific as to what you've run, and just pointing to a markdown page or something might be the most flexible way of doing this. Clearly a list of input parameter names (together with units) and if used, transformations (e.g. `TLAI = exp(-LAI*0.5)`). Also, a description of the output, and in the case of an spectral emulator, an `n_bands` vector with the bin centers (or an `n_bands *2` with the bin start and end positions) to describe the spectrum.

Additionally, we expect emulators to be geometry dependent in many cases. This means that we want to store VZA, VAA, SZA, SAA and maybe RAA (=VAA-SAA), as well as possibly the  sensor/band name (from a database such as [e.g. this one](https://github.com/MarcYin/Spectral_Mapping/tree/master/RSRs)

Generally speaking, software will request to read in the emulator storage for a given model, geometry and/or band. So access to the metadata must be fast in finding this within the library.

## Possible formats

In the past, I have considered using HDF5. I sort of gave up because `h5py` is very stubborn and more difficult to store than needed. So for some time Python `.npz` files were also used. This isn't great, as it's not a standard format, and lots of the metadtaa were encoded in the e.g. the filename, which isn't a great idea. 

## Implementation
### HDF5

The HDF5 interface is around halfway there in the main codebase, although it is missing a lot of the metadata, but it might help as a start. I'm not sure how to best store metadata, and possibly band denominations. 
**Thoughts** I'm not very happy about HDF5: it adds an extra dependency for something that's not very flexible. The only real advantage is that you can have a monolithic "emulator library file". 

### Plain file structure
After all, the previous structure can also be stored in a bunch of plain binary files (zipped if it makes sense, although the data are already compressed by definition!) inside folders, with some metadata stored in YAML or some other plan text format. This also makes the library available to other languages, and it's not that hard to implement.  
