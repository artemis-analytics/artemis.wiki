# Build Artemis

The following instructions will assist you in building Artemis depending on your environment.

## Linux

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

## macOS

To build Artemis with macOS, you need to update gcc and create a conda environment with all the dependencies. These instructions assume that you are using macports (https://www.macports.org/). You can install it by following these instructions, according to your os version: https://www.macports.org/install.php.
1) Create a conda environment from the environment-macos.yaml file.
2) Install gcc9 from macports.
   ```
   sudo port install gcc9
   ```
3) Set gcc9 as your gcc.
   ```
   sudo port select --set gcc mp-gcc9
   ```
4) Build fwfr and artemis.
   ```bash
   mkdir <workspace>
   cd <workspace>
   git clone https://github.com/ryanmwhitephd/artemis.git
   git clone https://github.com/ke-noel/fwfr.git
   conda env create -f artemis/environment-macos.yaml
   conda activate artemis-dev
   cd fwfr
   ./install.sh --source
   cd ../artemis
   python setup.py build_ext --inplace install
   python -m unittest
   ```