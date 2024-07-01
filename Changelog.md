# v1.0.5 (To be Released): Action test run
* Added test execution on-action (skipping Emap2sec for lack of GPU access, and MainMast for unability to install scipion-em-phenix)

# v1.0.4: Fixed auto release action (I hope this time)
* Added python module name variable to obtain version
* Release name now won't duplicate letter "v" at the beginning

# v1.0.3: Fixed auto release action
* Fixed incorrect param in external action

# v1.0.2: Bug fixes & action improvement
* Fixed Emap2sec test's params so that it matches updated protocol params
* Freed up space in worker to avoid disk getting full while running action

# v1.0.1: Minor patches
* Temporarily removed scipion-em-phenix from auto installation (causes errors)
* Added import check with meaningful error message
* MainMast's error control now produces a more specific exception

# v1.0: Major release
* Fixed and standardized installation process
* Added new protocols Emap2sec and MainMastSeg
* Added tests