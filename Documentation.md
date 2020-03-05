# Documentation
Latest official Artemis documentation available here: https://pyartemis.readthedocs.io/en/latest/. Documentation should be submitted in restructured text (rst) files.

Basic instructions to create a Sphinx powered documentation project: https://docs.readthedocs.io/en/stable/intro/getting-started-with-sphinx.html

Suggestions as to how and why to write documentation: https://www.writethedocs.org/guide/writing/beginners-guide-to-docs/#id1

Basic reStructured Text markup syntax: http://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html

Built-in "functions" for Sphinx: http://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html

The actual reStructured Text specification: https://docutils.sourceforge.io/docs/ref/rst/restructuredtext.html

## Style
Numpy style docstrings with the Napoleon extension. For more information on writing docstrings see the following:

* https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html
* https://docs.scipy.org/doc/numpy-1.15.0/docs/howto_document.html

### Modules
Place a short docstring at the start of each module, after the license info. 

### Classes
Write the docstrings for the class, describing attributes, parameters passed to `__init__`, etc at the start of the class before the `__init__`. Do not write docstrings in the `__init__` function.

### Methods
Add docstrings describing function, parameters, returns and exceptions

An example can be found in `artemis/algorithms/dummyalgo.py`

## Environment
To build Artemis documentation, you need to have Sphinx installed.
```
conda install sphinx -c conda-forge
````
You also need the Sphinx RTD Theme.
```
conda install sphinx_rtd_theme -c conda-forge
```

Make sure to build the package with any changes in docstring.
```
python setup.py build_ext --inplace install
````
Next, go to the `docs` directory and build
```
make clean
make html
```
To check the documentation locally, open <path_to_artemis>/docs/_build/html/index.html

## How to publish
Documentation is published on the readthdocs website, under the pyartemis project. As a maintainer, you are able to publish a variety of versions of the documentation.

### Build master branch
1) Go to the pyartemis project: https://readthedocs.org/projects/pyartemis/
2) Under "Build a version", ensure "latest" is selected.
3) Click "Build version" button.

### Build a different branch
1) Create the branch on github.
2) Go to the pyartemis project: https://readthedocs.org/projects/pyartemis/
3) Go to "Versions".
4) Find the branch in the list "Activate a version" and click the "Activate" button. Please note, it can take a long time for the branch to appear if you have created it recently.
5) Go to the "Overview" tab.
6) Under "Build a version", ensure the branch you want is selected.
7) Click "Build version" button.

### View different version of the documentation
Go to the https://pyartemis.readthedocs.io/en/latest/ website and click on the "v: latest" menu at the bottom left of the page. This will allow you to select different parameters, from HTML/PDF/EPUB downloads to versions of the documentation.