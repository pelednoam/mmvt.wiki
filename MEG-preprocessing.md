### Resting state preprocessing

For MEG resting state analysis, first, we need to create a time course per cortical label. This can be done using one call to the MEG preprocessing script:

`python -m src.preproc.meg -s subject-name -a atlas-name -t rest -f rest_functions --l_freq low-freq --h_freq high-freq --windows_length window-length --windows_shift windows-shift`

Where low-freq and high-freq are the band limit for filtering. Instead of reconstructing the source for all the raw data at once, the script divides the raw data into epochs (windows), and reconstruct the time course separately for each window. In case you are interested only in calculating a global measurement of the resting state data, you can set the windows-shift to be equal to the window-length (10s for example), and then just concatenate the windows. If you are interested also in calculating the resting state dynamics, set the windows-shift to a 1/n of the window-length, and calculate the connectivity measurement for each window. 
The consecutive steps are the following:

1. The raw data (sensors level) is filtered according to low-freq and high-freq:
    * low_freq < high_freq: band-pass filter
    * low_freq > high_freq: band-stop filter
    * only low_freq: high-pass filter
    * only h_freq: low-pass filter
2. The data is segmented into windows of window-length length (ms) and windows-shift (ms). 
3. The forward model and inverse operator are calculated (if they don't exist)
4. The source is reconstructed for each window separately using the selected inverse method. The default is dSPM.
5. For each label, according to the atlas-name (the default is aparc.DKTatlas40), the time course is extracted using the selected extract-mode (the default is mean_flip) 

For example, you wish to calculate the resting state dynamics of 0.5s windows length in the alpha band, using [laus125](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0048121) as atlas, MNE as inverse method and calculate the pca-flip of each label:

`python -m src.preproc.meg -s subject-name -a laus125 -t rest -f rest_functions -i MNE --l_freq 8 --h_freq 10 --windows_length 500 --windows_shift 100 --extract_mode mean_flip`

