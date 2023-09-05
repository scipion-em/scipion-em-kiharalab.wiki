# Requirements
You will need to use [scipion3](https://scipion-em.github.io/docs/docs/scipion-modes/how-to-install.html) to install and run these protocols.

External softwares [DAQ](https://github.com/kiharalab/DAQ), [Emap2sec](https://github.com/kiharalab/Emap2sec), [Emap2sec+](https://github.com/kiharalab/Emap2secPlus), and [MainMastSeg](https://github.com/kiharalab/MAINMASTseg) are installed automatically by Scipion.

***

# Installation steps
**Note:** Emap2sec+ needs an Nvidia GPU to run.

* **Install the stable version**

    Through the plugin manager GUI by launching Scipion and following `Others -> Plugin Manager`, or by running command:

    `scipion3 installp -p scipion-em-kiharalab`

* **Developer's version**

    1. **Download repository**:

        `git clone https://github.com/scipion-em/scipion-em-kiharalab.git`

    2. **Install**:

        `scipion3 installp -p /path/to/scipion-em-kiharalab --devel`

        Remember to substitute `/path/to/scipion-em-kiharalab` with the path to your `scipion-em-kiharalab` directory.

***

# Packages & enviroments
Packages installed by this plugin can be located in `/path/to/scipion/software/em/`.

The following packages will be created:

* daq-`version`
* emap2sec-`version`
* mainMast-`version`

Where `version` is the current version of that specific package.

Also, the following conda enviroments will be created:

* daq-`version`
* emap2sec-`version`
* emap2secPlus-`version`

**NOTE:** As of today, Scipion does not automatically uninstall the conda enviroments created in the installation process when uninstalling a plugin, so keep this list in mind if you want to clean up some disk space if you need to uninstall this one.