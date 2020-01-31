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

## Environment
To build Artemis documentation, you need to have Sphinx installed.
```
conda install sphinx -c conda-forge
````
You also need the Sphinx RTD Theme.
```
conda install sphinx_rtd_theme -c conda-forge
```