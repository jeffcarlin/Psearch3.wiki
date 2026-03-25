### Jeff's instructions on running:

`conda activate lightcurves`

`cd /Users/jcarlin/repos/Psearch3/examples/sx_phe_ComCam` (where I've put the example script)

`python psearch_ComCam_SXPhe_variable.py`

***

### Issues I'd like to address:
* relies on psearch_py.py in the working directory -- turn this into proper modules that can be imported, etc.
* rewrite so one can run it interactively within scripts rather than always printing results to the screen
* requires compiled C code in working directory
