Install COMSYL dependences
==========================


First some MPI tools. For Ubuntu: 

```
sudo apt-get install openmpi-bin
sudo apt-get install openmpi-common
sudo apt-get install openmpi-doc
sudo get-apt install libopenmpi-dev

```


Then install PETSC and set the environment: 
```
git clone -b maint https://bitbucket.org/petsc/petsc petsc
cd petsc
./configure --with-scalar-type=complex --with-debug=0

echo "Set PETSc environment variables! Maybe to .bashrc"
export PETSC_DIR=/users/srio/OASYS_VE/comsyl_srio/petsc
export PETSC_ARCH=arch-linux2-c-opt

```

Then install SLEPc
```
# Install SLEPc (see web)
# Configure SLEPc, it will read configure parameters from PETSc installation
export SLEPC_DIR=/users/srio/OASYS_VE/comsyl_srio/slepc-3.7.3
```

Now the Python bindings:

```
# install Cython. See https://pypi.python.org/pypi/Cython/

git clone https://bitbucket.org/petsc/petsc4py.git
cd petsc4py
git checkout maint
python setup.py build develop


git clone https://bitbucket.org/slepc/slepc4py.git
cd slepc4py
python setup.py build develop


```

And finally COMSYL:

```
# comsyl

git clone <site_under_construction> comsyl
cd comsyl/BeamlineComponents
git submodule update --init --recursive

```

