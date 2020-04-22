# Build Artemis

The following instructions will assist you in building Artemis depending on your environment.

## In place install

### Linux

All build dependencies for Linux are present in the Conda environment file.
```bash
mkdir <workspace>
cd <workspace>
git clone https://github.com/ryanmwhitephd/artemis.git
git clone https://github.com/ke-noel/fwfr.git
conda env create -f artemis/environment-linux.yaml
conda activate artemis-dev
cd fwfr
./install.sh --source
cd ../artemis
python setup.py build_ext --inplace install
python -m unittest
```

### macOS

To build Artemis with macOS, you need to update gcc and create a conda environment with all the dependencies. These instructions assume that you are using macports (https://www.macports.org/). You can install it by following these instructions, according to your os version: https://www.macports.org/install.php.
1) Install gcc9 from macports.
   ```bash
   sudo port install gcc9
   ```
2) Set gcc9 as your gcc.
   ```bash
   sudo port select --set gcc mp-gcc9
   ```
3) Build artemis. We haven't figured out how to build fwfr right now.
   ```bash
   mkdir <workspace>
   cd <workspace>
   git clone https://github.com/ryanmwhitephd/artemis.git
   conda env create -f artemis/environment-macos.yaml
   conda activate artemis-dev
   cd ./artemis
   python setup.py build_ext --inplace install
   python -m unittest
   ```

## Conda-build

There's a conda-build feature that can test a package after it's built. We are currently using it in a naive fashion, via a run_test.py script.

https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#test-section

### Upload Package

If you have not installed the Anaconda client, do so:
```
conda install anaconda-client -c conda-forge
```

To upload a package, it must be built. Once built, take note of the location of the package. Afterwards, you can install the package as follows.
```
anaconda login # This may or may not be needed everytime.
anaconda upload --user artemis-analytics /path/to/package/package.tar.bz2
```
If you have trouble uploading to Artemis-Analytics, please let the admins know. You may not have upload access.

Here are some links for additional documentation:
- https://docs.anaconda.com/anaconda-cloud/user-guide/tasks/work-with-organizations/
- https://docs.anaconda.com/anaconda-cloud/user-guide/tasks/work-with-packages/#cloud-conda-packages

## Linting

We are recommending using black formatter along with flake8. 
Vim integration with black is possible with vim python3.6+ support. 

`brew install vim` will install vim with python3.6+ support.

In your vimrc file, it is possible to use Vundle or plug to manage the plugin. The following will Autoinstall black for plug. 
```
"vim-plug
if empty(glob('~/.vim/autoload/plug.vim'))
  silent !curl -fLo ~/.vim/autoload/plug.vim --create-dirs
    \ https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
  autocmd VimEnter * PlugInstall --sync | source $MYVIMRC
endif

call plug#begin('~/.vim/plugged')
Plug 'psf/black', { 'tag': '19.10b0' }
call plug#end()
```
First start of vim, black should be installed in a virtualenv. There is a known error with the recent black vim master. A workaround for fixing black is mentioned here: https://github.com/psf/black/issues/1293#issuecomment-594459074
```
source ~/.vim/black/bin/activate  # make sure to install in the right venv
pip install --upgrade git+https://github.com/psf/black.git
```

Now run black from inside vim with the command `Black`

Next, integrate flake8 with black using flake8-black
conda install -c Conda-forge flake8-black
Linting is enforced in a PR. Ensure the branch succeeds flake8 linter:
```bash
flake8 --exclude=artemis/io/protobuf artemis
```

Install the flake8 module to the conda environment
```bash
conda install flake8 -c conda-forge
```

To learn more, see the links:
https://pypi.org/project/flake8-black/
https://black.readthedocs.io/en/stable/index.html
https://github.com/junegunn/vim-plug