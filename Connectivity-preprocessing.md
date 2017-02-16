Currently this tool support functional connectivity between cortical labels (fMRI/MEG) or invasive electrodes.
There are two preprocessing steps that are needed to create the connectivity files for display:
1. Preprocess the given modality (fMRI/MEG/electrodes) input files.
2. Preprocess the output of the first step to create the connectivity files necessary for display.

### fMRI connectivity preprocessing
Given the low time resolution, only resting state data is supported for functional connectivity. To analyze the resting state fMRI data, you need to call the fMRI preprocessing as the following:

`python -m src.preproc.fMRI -s subject-name -a atlas-name -f analyze_resting_state --fmri_file_template file-template `

This call will load the fMRI file according to the given template for each hemisphere, morph the labels of the given atlas if the 