# Install Custom Python Packages on Biocluster (from JBL)

When installing with "--user" pip will install under the following
directory:
   /rhome/jlandis/.local

Your binary for msbwt  is under the "bin" sub-directory (installed via pip,
default Python 2.7):
   /rhome/jlandis/.local/bin/msbwt
You can call this program directly, as shown above, and it should work fine
in your default environment.

Since you already have msbwt installed and working you do not need to
anything further.
However, I would like to leave you with a few things of note, so that
future development should be easier.

When installing with pip, Python packages are under the following
sub-directory:

   /rhome/jlandis/.local/lib/python2.7/site-packages


To enable newly installed pip packages under ".local" you will have to add
them to the proper environment variables, like so:

    export PATH=/rhome/jlandis/.local/bin:$PATH
    export
PYTHONPATH=/rhome/jlandis/.local/lib/python2.7/site-packages:$PYTHONPATH

This example is for Python 2.7 specifically.


As you can see the "--user" method of installing, and using, software could
potentially get messy with multiple versions of Python.
It might be better to create a conda virtual environment to manage your
installations:

https://hpcc.ucr.edu/manuals_linux-cluster_package-manage.html#virtual-environments
In this way you full control over the installed packages, so no "--user" is
required.
Also you do not have to worry about setting any environment variables, it
is done automatically with "conda activate" and "conda deactivate".



