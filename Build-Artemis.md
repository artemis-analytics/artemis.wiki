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

## Linting

Linting is enforced in a PR. Ensure the branch succeeds flake8 linter:
```bash
flake8 --exclude=artemis/io/protobuf artemis
```

Install the flake8 module to the conda environment
```bash
conda install flake8 -c conda-forge
```