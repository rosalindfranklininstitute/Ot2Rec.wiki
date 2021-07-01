# Software requirements (external prerequisites)
* CUDA
* Motioncor2
* ctffind
* IMOD
* miniconda

# Obtaining Ot2Rec
Ot2Rec can be obtained by cloning this repository
```
git clone https://github.com/MasterVexillen/Ot2Rec.git
```

# Installing Ot2Rec
1. You will need miniconda. If you have not yet installed miniconda yet, you can obtain it by following the instructions [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html).

2. (Optional, but recommended) Update miniconda
   ```
   conda update conda
   ```

3. Once miniconda is set up, create a virtual environment for Ot2Rec and activate the environment
   ```
   conda create --name o2r
   conda activate o2r
   ```

4. Install the prerequisite Python packages
   ```
   conda config --add channels conda-forge
   conda install --file requirements.txt
   ```
   (NB. the first line is required as some of the packages are only available via conda-forge)

5. Go to the Ot2Rec folder and install Ot2Rec
   ```
   cd /path/to/Ot2Rec/
   python setup.py develop
   ```