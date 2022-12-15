**Edit 15/12/22: This page is now deprecated**

In this document, we will go through the processes of Ot2Rec step-by-step together using some sample data in the `Ot2Rec/demo` folder.

# 0. Overview of functionality
Ot2Rec is capable of carrying out the following tasks:
1. Creating new project and collecting raw data
2. Performing motion correction of raw images
3. Estimating contrast transfer function (CTF) of each dataset (tilt-series)
4. Creating individual stacks for each tilt-series and aligning the stacks
5. Reconstructing the aligned stacks to form final tomograms

Operations of each task will be explained in details below.

The basic format of the commands with which Ot2Rec functions are called is
```
o2r.TASK.<operation> project_name
```
where the `TASK` parameter is one of the following

TASK | Description
---- | -----------
new | Initialising a new project
get_master | Collect raw data and create master metadata file
mc | Motion correct images from specified tilt-series
ctffind | Estimate tilt-series CTF
align | Create stacks and align them
recon | Reconstruct aligned stacks

***
# 1. New project and data collection
To start a new project, it is recommended to create a new folder for the project (which is called `demo` here) specifically. In this tutorial, the project folder `demo` has been created for you, in which you will find the `raw` folder with all the raw images you will need for this tutorial included.

In the `demo` folder, create a new folder named `processing` in which you will do all the image processing. 
```
cd /path/to/Ot2Rec/demo
mkdir processing
```
The benefit of creating a separate folder for processing is that the outputs will not be mixed with the inputs.

In the `processing` folder, run Ot2Rec for the first time to initialise the project. 
```
cd processing
o2r.new demo
```
The argument `demo` in the second command determines the name of the project.  
**(Warning: The project name is used throughout the processing stages and is used as the handle for file checking. DO NOT CHANGE AFTER INITIALISATION.)**

There should now be a config file named `demo_proj.yaml`. Open the file using any text editor. There should be 5 lines in the file
```
source_folder: ../raw/
TS_folder_prefix: '*'
image_stack_field: 1
image_tiltangle_field: 3
source_TIFF: true
```
Here, `TS_folder_prefix` is the _common_ prefix of the folders holding the raw images. For instance, if the folders for the tilt-series are named `TS_01`, `TS_02` etc., then `TS_folder_prefix` = 'TS_'.

The `image_stack_field` and `image_tiltangle_field` parameters tell the program where to find the _tilt-series number_ and the _tilt angles_ from the image file names. For example, if an image in tilt series 1 (taken at the sample tilt angle -60 degrees) has the file name `TS_01_0001_-60.0.tif`, with `01` being the tilt series index, `0001` the index of image in the stack, and `-60.0` the tilt angle, then `image_stack_field` = 1 and `image_tiltangle_field` = 3.  
**(Note: the field numbers obey the Python indexing rule, where the first field has index 0.)**  

Lastly, the `source_TIFF` parameter tells the program whether the raw images are in the TIFF format or not. If set to `false`, the program automatically assumes the images are MRCs.

**Since the names of files in the raw folder are set to the default values, there is nothing to change in the file.**

Now that the project master config file has been set up, the next step will be to collect the raw images and compile a master metadata for the entire project. To do this, simply use the command
```
o2r.get_master demo
```
and you should get a `project_master_md.yaml` file.  
**(Warning: This file contains information (raw path, tilt series number, sample tilt angle) about the raw images being collected, and should _not_ be altered manually.)**

***
# 2. Motion correction
Most of the time when images are taken by the microscope, the samples of interest would not be positioned directly on the tilting axis of the sample plane. Therefore, not only rotational factors of the samples, but also translational factors have to be taken into account when we do image reconstruction. Moreover, there might also be undesired vibrations in the sample which could cause artefacts in the images, in turn making the production of clean tomograms very difficult. Therefore we need to correct for these motions before carrying on to subsequent stages.

Motion correction in Ot2Rec is performed with the external program MotionCor2. To use MotionCor2, we need to first load the module in:
```
module load motioncor2
```