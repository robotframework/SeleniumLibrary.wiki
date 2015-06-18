**Note: This page is still under construction.**

Building a Distribution
-----------------------

To build a distribution, run::

	python build_dist.py <path to python 2.6 binary> <path to python 2.7 binary>

This script will:

- Generate source distribution packages in .tar.gz and .zip formats
- Generate Python eggs for Python 2.6 and 2.7
- Generate binary installers for Windows x86 and x64 (if run on Windows)
- Generate a demo distribution package in .zip format.
- Re-generate keyword documentation in doc folder

Note: The Windows installers will only be built if the script is run on
a Windows machine. If the rest of the distribution has been built on
a non-Windows machine and you want to build just the Windows installers,
use the --winonly flag::

	python build_dist.py --winonly <path to python 2.6 binary> <path to python 2.7 binary>


Publishing a New Release
------------------------

Build the distribution, this time with the --release flag::

	python build_dist.py --release <path to python 2.6 binary> <path to python 2.7 binary>

In addition to building the distribution, this will:

- Register the release/version with PyPI
- Upload the binaries to PyPI for the new release/version

After building and releasing to PyPI:

- Upload dist packages to the `downloads section on GitHub`_ (all dist packages except the eggs)
- Publish the keyword documentation (see `Pushing Keyword Documentation`_)
- Tag the release (see `Tagging a Release`_)

Note: To publish a release, you will need to:

- Register an account on PyPI_ and be given rights to the package by a package owner
- Setup your `.pypirc file`_ (goes in the root of your home directory)