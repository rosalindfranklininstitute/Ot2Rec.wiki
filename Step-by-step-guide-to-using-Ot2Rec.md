# Overview of functionality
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

# New project and data collection
To start a new project, it is recommended to create a new folder for the project (which is called `project` here, for example) specifically, in which two subfolders are created, namely `raw` and `processing`.
```
mkdir project
cd project
mkdir raw processing
```

In the `processing` folder (where all the intermediary and final images, and processing logs are saved), run Ot2Rec for the first time to initialise the project.
```
cd processing
o2r.new project
```
There should now be a _config_ file named `project_proj.yaml`. 

Open the file using any text editor. There should be 5 lines in the file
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


***

Now that the project master config file has been set up, the next step will be to collect the raw images and compile a master metadata for the entire project. To do this, simply use the command
```
o2r.get_master project
```
and you should get a `project_master_md.yaml` file.  
**(Warning: This file contains information (raw path, tilt series number, sample tilt angle) about the collected images and should _not_ be altered manually.)**