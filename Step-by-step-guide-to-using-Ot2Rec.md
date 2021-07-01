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