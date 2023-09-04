# Protocol Summary
This plugin contains the following protocols:
* **DAQ model validation:** Executes the DAQ software to validate a structure model.
* **Emap2sec:** Identifies protein secondary structures.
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

***

## Emap2sec
This protocol integrates both [Emap2sec](https://github.com/kiharalab/Emap2sec) and [Emap2sec+](https://github.com/kiharalab/Emap2secPlus), acting as an interface between the user and both softwares.

### Parameters
#### Tab: Input
##### General parameters
* **Execution type**: (Default = `Emap2sec`)Defines the type of execution between Emap2sec and Emap2sec+. Emap2sec+ can only be run on GPU, while Emap2sec runs on CPU. **Note:** Emap2sec+ generally provides better results than Emap2sec, so it is recommended to use it whenever is possible instead of Emap2sec.
> Options:
> 1. Emap2sec: CPU only execution, results might be slightly worse than Emap2sec+.
> 2. Emap2sec+: GPU based execution, results might be slightly better than Emap2sec.
* **Input volume**: The electron map from which the predictions will be obtained.
* **Contour**: Level of isosurface to generate density values for. When using Emap2sec as Execution type, `0.0` should be used for simulated maps, and the author recommended contour level for experimental EM maps. When running mode Emap2sec+, author recommended contour level should be used to predict using a specific model, or `0.0` to indicate that no contour is defined, which will use a general purpose model.
* **Clean temporary files**: (_Advanced_, Default = `True`) If set to `True`, temporary files will be removed after finishing the execution to reduce unnecessary disk usage.
* **Protein id**: [Available when: Execution type = `Emap2sec`] (_Advanced_, Optional) Unique protein identifier. Either EMID or SCOPe ID can be used. For example, protein EMD-1733 in EMDB has the identifier `1733`.
* **Show Secondary Structures predicted data**: [Available when: Execution type = `Emap2sec`] (_Advanced_, Default = `True`) Set this option to show predicted data (Predicted secondary structures).
* **Mode**: [Available when: Execution type = `Emap2sec+`] (_Advanced_, Default = `Detect structures`) This option defines the execution mode for Emap2sec+. For detect-evaluate mode, evaluation results will show up in summary box.
> Options:
> 1. Detect structures: Detect structures for EM Map
> 2. Detect-evaluate structures: Detect and evaluate structures for EM map with pdb structure
> 3. Detect DNA/RNA & protein: Detect DNA/RNA and protein for experimental maps. Only available with 4 fold models
* **Map type**: [Available when: Execution type = `Emap2sec+`] (_Advanced_, Default = `Experimental map`) This option defines the type of input map to be used.
> Options:
> 1. Simulated map at 6Å
> 2. Simulated map at 10Å
> 3. Simulated map at 6-10Å
> 4. Experimental map
* **GPU id**: [Available when: Execution type = `Emap2sec+`] (Default = `0`) Selects GPU id where the process will run on.
* **Input atom struct**: [Available when: Execution type = `Emap2sec+` and Mode = `Detect-evaluate structures`] Defines the atomic struct to evaluate the model with.
* **Number of classes**: [Available when: Execution type = `Emap2sec+` and Mode != `Detect DNA/RNA & protein`] (_Advanced_, Default = `4`) Number of classes to differentiate between. Not available for Detect DNA/RNA & protein mode.
* **Fold model**: [Available when: Execution type = `Emap2sec+` and Mode != `Detect DNA/RNA & protein` and Map type = `Experimental map`] (_Advanced_, Default = `Fold 3`) Set this option to specify the fold model used for detecting the experimental map. This param is not available for DNA/RNA & protein detection.
> Options:
> 1. Fold 1
> 2. Fold 2
> 3. Fold 3
> 4. Fold 4
* **Custom model path**: [Available when: Execution type = `Emap2sec+` and (Fold = `Fold 4` or Mode = `Detect DNA/RNA & protein`)] (_Advanced_, Optional) Set this option to specify the path to a custom model to be used by Emap2sec+. The model needs to have the same directory and file structure as the models included with this protocol. This means that, for each file or folder that exists within the example model, a file or folder (same type of element) with the same name must exist. You can download a sample model to check the folder structure from [here](https://kiharalab.org/emsuites/emap2secplus_model/nocontour_best_model.tar.gz). Custom models can only be used with 4 fold networks.
* **Get confident results**: [Available when: Execution type = `Emap2sec+`] (_Advanced_, Default = `True`) Set this option to only accept as valid predictions the ones with a 90%+ probability.

##### Trimmap generation parameters
[Available when: Execution type = `Emap2sec`]
* **Stride size**: (_Advanced_, Default = `4`) This option sets the stride size of the sliding cube used for input data generation. We recommend using a value of `4` that slides the cube by 4Å in each direction. Decreasing this value by 1 produces 8 times more data (increase by a factor of 2 in each direction) and thus slows the running time down by 8 times so please be mindful lowering this value.
* **Sliding cube dimensions**: (_Advanced_, Default = `5`) This option sets the dimensions of sliding cube used for input data generation. The size of the cube is calculated as `2vw+1`. We recommend using a value of `5` for this option that generates input cube of size `11*11*11`. Please be mindful while increasing this option as it increases the portion of an EM map a single cube covers. Increasing this value also increases running time.
* **Normalization type**: (_Advanced_, Default = `Global`) Set this option to normalize density values of the sliding cube, used for input data generation, by global or local maximum density value.
> Options:
> 1. Global
> 2. Local

### Validation
This protocol has the following conditions to be able to run:
* If Execution type is `Emap2sec+` a Nvidia GPU needs to be detected via `nvidia-smi` command.