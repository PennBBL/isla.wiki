Welcome to the isla wiki!

Here I'll walk you through the steps I used to get to this point in the project. At the moment, we are concerned by a lack of consistent results with previous runs. Basically, in this project folder, we wanted to reproduce the code that Dr. Kristin Linn wrote so that we could extrapolate her findings. All of her original code is also in [this directory](https://github.com/PennBBL/isla/tree/master/code/final_code_Kristin). So how did we get here...?

# Step 1: Reproducing PNC Sample

We first reproduced the PNC sample using [this script](https://github.com/PennBBL/isla/blob/master/code/ReproducibilityScripts/n1601_SampleCreationNotebook.md), and wrote the result out to the `data` directory. We also reproduced the mask to be used for this sample [here](https://github.com/PennBBL/isla/blob/master/code/ReproducibilityScripts/Mask_Reproduction.md).

# Step 2: Reproducing ISLA Maps

We then reproduced ISLA maps on a small sample to get an idea of how the partial volume correction works. This is documented [here](https://github.com/PennBBL/isla/blob/master/code/ReproducibilityScripts/ReproduceISLA.md), with the actual script run [here](https://github.com/PennBBL/isla/blob/master/code/ReproducibilityScripts/ReproduceISLA.R). We additionally created smoothed maps [here](https://github.com/PennBBL/isla/blob/master/code/ReproducibilityScripts/SmoothCBF.md).

# Step 3: Calculating Full Maps

Satisfied with the reproduction, we moved onto the full sample. We had two versions of the `imco` package, the first (denoted version 1) using a `size` parameter for the voxels, and the second (denoted version 1.6) using `fwhm`. For `size`, we calculated two maps using 3 and 4, and for `fwhm`, we created one map where `fwhm`=4. Calculating the maps consisted of first trying to loop over the entire sample in series, shown [here](https://github.com/PennBBL/isla/blob/master/code/ISLA_Maps/Calculate_ISLA_Maps.md), but later in parallel as we wanted to speed it up using an SGE task array job, shown [here](https://github.com/PennBBL/isla/blob/master/code/ISLA_Maps/CalculateISLAMaps_Parallel.md). Lastly, we also created the smoothed images [here](https://github.com/PennBBL/isla/blob/master/code/Smoothing/SmoothCBF.md), with code for CBF, Alff, and Reho smoothing included.

# Step 4: `voxelwrapper`

To run ISLA, we were encouraged to use the `voxelwrapper` package as opposed to `flameo` as Dr. Linn did (although there is an example of using flameo to model raw CBF, which we practiced while waiting for other processes, and can be found [here](https://github.com/PennBBL/isla/blob/master/code/FlameoModels/FlameoRawCBFModel.md)). `voxelwrapper` was written by Angel, and the original repo can be found [here](https://github.com/angelgar/voxelwiseWrappers). However, we forked this repo and added it as a [submodule to our project](https://github.com/TinasheMTapera/voxelwiseWrappers), as there were a few changes we made. You can see line by line changes by using the compare tool on Github, [like so](https://github.com/angelgar/voxelwiseWrappers/compare/master...TinasheMTapera:master). Currently, the major recommended change is removing a section of code to create a 4D image of the inputs in session and writing it out to file, and then converting said 4D image to matrix with a function `ts2matrix()`. We replace this with the `ANTsR::imagesToMatrix()` function. This significantly improves calculation time and corrects for bugs we were getting from this process ([see this error on slack](https://upenncnip.slack.com/archives/CEZA6UB5K/p1547848547063300) and [this recommendation](https://upenncnip.slack.com/archives/CEZA6UB5K/p1548202126108700)). Another noticeable change is allowing the user to direct their output to non-existing subdirectories using `dir.create(..., recursive = TRUE)`.

# Step 5: Running ISLA

We run ISLA using `qsub`, and each ISLA image is documented running [here](https://github.com/PennBBL/isla/tree/master/code/VoxelWrapperModels/CBF). Basically, we use `knitr` to convert raw R script into a markdown notebook, so that each model script`.R` has a corresponding notebook `.md` in the directory. When we run `knitr`, the script is executed, and so in the script we write out the `qsub` call and launch it in the same session as when we create a notebook. This helps reduce redundancy and error between copy-pasting things into separate `.sh` scripts.

# Step 6: Visualising the Results

Lastly, we visualise the results [here](https://github.com/PennBBL/isla/blob/master/code/VoxelWrapperModels/ResultNotebooks/CBF_Results_imco1_6.md), where we show the number of voxels that had significant FDR adjusted *p*-values for each model. Current concerns are that the sex by age interaction does not have a majority of significant voxels for the ISLA CBF model, which is the expected result.