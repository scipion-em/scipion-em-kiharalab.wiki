# MainMastSeg: Segment map
This protocol integrates [MainMastSeg](https://github.com/kiharalab/MAINMASTseg), acting as an interface between the user and that software.

This plugin deppends on plugin [scipion-em-phenix](https://github.com/scipion-em/scipion-em-phenix) in order to work properly.

***

## Parameters
### Tab: Input
#### General parameters
* **Input volume**: Volume to be segmented.
* **Map symmetry**: Point group symmetry of input volume (all point group symmetries are allowed except C1). **NOTE:** Symmetry has to be `CX`, where `X` is any integer greater than `1`.
* **Threshold**: (Default = `0.0`) Threshold of density map.
* **Combine masks**: (Default = `False`) If set to `True`, all the segmented regions detected will be combined into a single identifier mask. This means that, if combine is selected, output object will be type `Volume`, `SetOfVolumes` otherwise.
* **Clean temporary files**: (_Advanced_, Default = `True`) This param defines if temporary files should be removed after finishing the execution. This is useful to reduce unnecessary disk usage.

***

## Execution requirements
This protocol has the following conditions to be able to run:
* Plugin `scipion-em-phenix` must be properly installed.
* Map symmetry must be `CX`, where `X` is an integer greater than `1`.

***

## Tests
This protocol has an integrated test that can be run using the following command:

`scipion3 tests kiharalab.tests.test_mainmast.TestMainMastSeg`