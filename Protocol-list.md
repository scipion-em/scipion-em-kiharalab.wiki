# Protocol Summary
This plugin contains the following protocols:
* **DAQ model validation:** Executes the DAQ software to validate a structure model.
* **[Emap2sec](https://github.com/scipion-em/scipion-em-kiharalab/wiki/Protocol:-Emap2sec):** Identifies protein secondary structures.
* **Segment map:** Performs the segmentation of maps into different regions by symmetry using MainMast software.

# Protocol details
## DAQ model validation
This protocol integrates [DAQ model validation](https://github.com/kiharalab/DAQ), acting as an interface between the user and DAQ.
This protocol allows both CPU and GPU usage modes, according to the user's preference.

### Parameters
#### Tab: Input
##### Scipion parameters
* **GPU IDs**: (Default = `True`, `0`) If set to `True`, the GPU with the given id will be used to perform calculations (faster). If set to `False`, only CPU will be used.

##### General parameters
* **Input atom structure**: The atomic structure that will be validated.
* **Input volume**: The electron map corresponding to the input atomic structure.
* **Resample using ChimeraX**: (Default = `True`) If set to `True`, the input volume will be resampled to 1.0 using ChimeraX software. **NOTE:** ChimeraX needs to be installed in order for this parameter to be used, if it's set to `True`, but not installed, DAQ will produce an error.

##### Network parameters
* **Half window size**: (Default = `9`) Half of the window size that is used for smoothing the residue-wise score based on a sliding window scanning the entire sequence.
* **Stride**: (Default = `1`) Stride step to scan the maps.
* **Voxel size**: (_Advanced_, Default = `11`) Input voxel size.
* **Batch size**: (_Advanced_, Default = `256`) Batch size for inference.
* **Cardinality**: (_Advanced_, Default = `32`) ResNeXt cardinality.