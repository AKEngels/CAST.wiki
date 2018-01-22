It is possible to call python2.7 scripts from CAST via the Python/C API (https://docs.python.org/2/c-api/). For an example how to do this see the DFTB interface (energy_int_dftb.cc) or the FEP analysis tool (in md.cc, function fepanalyze). Set everything that needs python in an environment defined by the USE_PYTHON flag so CAST still can be compiled without python. Py_Initialize() and Py_Finalize() are already called in the beginning and the end of the main.cc file respectively so you don't have to call these functions when adding new python code.

However this can cause problems because not all libraries that are needed by python are installed on the nodes of ECPC. So if you get an error message "ImportError: ***.so: cannot open shared object file: No such file or directory" this file is probably in the folder "/usr/lib64" or "/lib64". Just take it and copy it into the folder "/apps/lib64" then CAST should be able to find it (provided you have made the changes to you .cshrc file that are recommended in the CAST manual).

However you do not always get such an error message when something in python doesn't work but sometimes CAST just breaks with the message "Segmentation fault". Then go to any node (by "ssh nodeXX"), call python 2.7 (by "/apps/python27/bin/python2.7") and try the critical python commands manually. Then you should hopefully get an error message that helps you fix the error.

One possibility how this may happen is if you want to plot something with matplotlib.pyplot. Then the error can be fixed by doing
```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plot
```
instead of just
```python
import matplotlib.pyplot as plot
```
at the beginning of you python script.