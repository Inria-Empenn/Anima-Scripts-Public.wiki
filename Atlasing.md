This section describes atlasing scripts of Anima scripts. These scripts are special in Anima scripts as they use shell and the [OAR](http://oar.imag.fr) job submission system.

# Overall goal

Two scripts are available here that have to be run on a OAR cluster to work properly. They follow a modified Guimond et al. [1] method to compute an average unbiased atlas from respectively anatomical or diffusion tensor images.

The method proceeds iteratively by registering the images onto a current reference to compute the reference at the next iteration. The main modifications with respect to the original Guimond et al. method is to use the log-Euclidean framework on diffeomorphisms [2] to compute the average transformations. 

The two scripts then differ on the registration method used: anatomical image non linear registration [3] or DTI non linear registration [4].

# Data structure for atlas construction

The datasets are supposed to be named correctly and placed in the right folders so that the atlasing scripts will find them. Data should be organized like this:

```
Main folder
+-- Images
|  +-- Prefix_1.nii.gz
|  +-- Prefix_2.nii.gz
|  +-- Prefix_3.nii.gz
|  .
|  .
|  .
+-- Masks
|  +-- Mask_1.nii.gz
|  +-- Mask_2.nii.gz
|  +-- Mask_3.nii.gz
|  .
|  .
|  .
```

The main folder can be located anywhere, the prefix of the images names (i.e. `Prefix`) and their folder name (i.e. `Images`) are up to the user (but should not include spaces, special characters or accentuated characters by precaution). The images folder contains the images from which the atlas will be built (anatomical or DTI depending on the script), all suffixed from 1 to N without losing contiguity. 

The Masks folder and the subsequent names should be as shown here. They concern however only the anatomical images script for which they provide the mask of interest for each image that will be considered for average image construction.

# Atlasing scripts

With this folder structure, two scripts are available that follow the same idea: `animaBuildAnatomicalAtlas.sh` for anatomical atlas creation and `animaBuildDTIAtlas.sh` for DTI atlas creation. Both should be run from an OAR frontend machine as they start many jobs (N per iteration where N is the number of images, times a total of M iterations). 

To run them, do as follows after going to the main folder in the terminal:

`~/Anima-Scripts-Public/atlasing/anatomical/animaBuildAnatomicalAtlas.sh Images/Prefix <N> <M> <nCores>`

`~/Anima-Scripts-Public/atlasing/dti/animaBuildDTIAtlas.sh Images/Prefix <N> <M> <nCores>`

This runs an atlas construction over N images, performing M iterations of atlas creation and asking for nCores cores on each computer of the cluster for each job. 

Results are provided in the main folder in the form of an average image (`averageForm<M>.nii.gz` or `averageDTI<M>.nii.gz` depending on the script). Transformations bringing each individual image on the atlas can be found in the `tempDir` subfolder added by the script:

- `Prefix_<i>_aff_tr.txt`: affine transform from image i toward `averageForm<M-1>.nii.gz`
- `Prefix_<i>_bal_tr.nrrd`: non linear transform from affinely transformed image i toward `averageForm<M-1>.nii.gz`
- `sum.nii.gz`: average transformation whose inverse should be applied to get transformed images onto `averageForm<M>.nii.gz`

# References

1. A. Guimond, J. Meunier, J.P. Thirion. _Average brain models: A convergence study_, Computer Vision and Image Understanding, 77(2):192-210, 2000.
2. V. Arsigny, O. Commowick, X. Pennec, N. Ayache. _A Log-Euclidean Framework for Statistics on Diffeomorphisms_, 9th International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 924-931, 2006.
3. Olivier Commowick, Nicolas Wiest-Daesslé, Sylvain Prima. _Automated diffeomorphic registration of anatomical structures with rigid parts: application to dynamic cervical MRI_. 15th International Conference on Medical Image Computing and Computer Assisted Intervention, pp.163-70, 2012.
4. Ralph Suarez, Olivier Commowick, Sanjay Prabhu, Simon K. Warfield. _Automated delineation of white matter fiber tracts with a multiple region-of-interest approach_. NeuroImage, 59 (4), pp.3690-3700, 2012.
