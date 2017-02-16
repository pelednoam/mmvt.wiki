Currently this tool support functional connectivity between cortical labels (fMRI/MEG) or invasive electrodes.
There are two preprocessing steps that are needed to create the connectivity files for display:
1. Preprocess the given modality (fMRI/MEG/electrodes) input files.
2. Preprocess the output of the first step to create the connectivity files necessary for display.

### fMRI connectivity preprocessing
Given the low time resolution, only resting state data is supported for functional connectivity. To analyze the resting state fMRI data, you need to call the fMRI preprocessing as the following:

`python -m src.preproc.fMRI -s subject-name -a atlas-name -f analyze_resting_state --fmri_file_template fmri-file-template `

This call will load an fMRI file according to the given a template for each hemisphere, and calculate a time series for each label according to the given atlas (atlas-name). This function assumes that the data was already projected on the cortical surface. If this isn't the case, you should first project it, by calling the fMRI preprocessing as described [here](https://github.com/pelednoam/mmvt/wiki/fMRI-PET-preprocessing#loading-fmripet-raw-data). You just need to add the -f project_volume_to_surface flag to the call, to run only the projection function.
For example, lets say you've already processed your fMRI data with FsFast, and as result you got two files, subject-name.siemens.sm6.fsaverage.rh.nii.gz and subjext-name.siemens.sm6.fsaverage.rh.nii.gz where subject-name is the name of your subject. First, you need to copy those files to the links/fMRI/subject-name/ folder. The fmri-file-template is
{subject}.siemens.sm6.{morph_to_subject}.{hemi}.{format}. The code will put subject-name in {subject}, rh and lh in {hemi}