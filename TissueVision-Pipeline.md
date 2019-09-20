This pipeline was largely inspired by a paper written by our lab alumni Dr. Dulcie Vousden,  titled [Whole-brain mapping of behaviourally induced neural activation in mice](https://www.ncbi.nlm.nih.gov/pubmed/24760545). The main change is the substitution of our [in-house built modern neural network software](https://github.com/Mouse-Imaging-Centre/fastcell) in place of [CellProfiler](https://cellprofiler.org/) which used conventional image analysis algorithms.

# Reconstructing Slices from Tiles
The images acquired from the TissueVision machine should be in _tile_ format. For example, each brain may have 10*10 tiles per _slice_ and 200 slices in total, with an inter-slice gap of 75μm. The directory tree structure usually looks like `/path/to/project/PREFIX1-BRAINNAME/BRAINNAME-{0001-0200}/PREFIX2-{0-99999}_01.tif`, where the curly brackets are indeed regex expressions. All tiles corresponding to the same slice live in the same directory, and all slices corresponding to the same brain live in the same directory. Within each slice directory and the higher level brain directory, there should also be a `Mosaic_*.txt` file with pertinent image acquisition properties.

### `TV_stitch.py`
If your files are in the format specified above, you can stitch together the slices of each brain by running `TV_stitch.py /path/to/project/PREFIX1-BRAINNAME/BRAINNAME`. Note that the argument does not stop at the brain level, you have to provide the prefix to the slice directory level as `BRAINNAME`. A common optional flag is `--scaleoutput` which multiplies the slice's intensity before saving. Do `TV_stitch.py --help` for more information. **It is highly recommended to use `TV_slice_recon.py` described below instead.** Even if you have already stitched all your slices, it is still recommended to use the `TV_slice_recon.py` with a `--no-execute` flag just to create the proper `.csv` file for the downstream steps of the pipeline.

###  `TV_slice_recon.py`
`TV_slice_recon.py` is really just a convenience [Pydpiper](https://github.com/Mouse-Imaging-Centre/pydpiper) pipeline that takes care of `TV_stitch.py` for each brain you give it, while also creating a `.csv` file that can be used directly for the next step. Use `TV_slice_recon.py --num-executors 30 --pipeline-name Interesting_Project_Slice_Recon --csv-file whole_brains.csv`, where the --num-executors is the lesser of the number of brains you have, or the number of nodes you have access to on your cluster. Again, you can optionally specify `--scaleoutput` but it will be applied every brain. 

`whole_brains.csv` or whatever you give to `--csv-file` should contain at least 4 columns:
* `brain_directory` corresponding to `/path/to/project/PREFIX1-BRAINNAME`
* `brain_name` corresponding to `BRAINNAME`
* `Zstart` usually left blank unless you want to exclude the some slices from the beginning
* `Zend` usually left blank unless you want to exclude the some slices from the end
* and any optional columns that you would like to be propagated forward (usually relevant data for statistical analysis)

`TV_slice_recon.py` will write a convenience `TV_brains.csv` file where each row corresponds to a brain, and a very important `TV_slices.csv` file where each row corresponds to a _slice_; this file will be used for the next step of the pipeline. 

Do `TV_slice_recon.py --help` for more information.

# Segmenting Items of Interest and Reconstructing MINC Volumes from Slices
This step of the pipeline creates two minc volumes per brain. One MINC volume is anatomical; it is simply stacking the slices together. The other MINC volume has a voxel-to-voxel position correspondence with the anatomical MINC volume, where each voxel represents the number of items of interest (IOI) located at the voxel. This is achieved by first identify the IOI from the slices, then stacking those slices that represent these IOI.

Currently, the remainder of this pipeline is only supported on [ComputeCanada's Graham Cluster](https://docs.computecanada.ca/wiki/Graham).

### `TV_minc_recon.py`
If you used `TV_slice_recon.py` which is highly recommended, you can simply pass `TV_slices.csv` onto this step of the pipeline. Do `TV_minc_recon.py --num-executors 500 --pipeline-name Interesting_Project_MINC_Recon --csv-file TV_slices.csv --temp-dir deep_segment_temp --deep-segment-pipeline /home/nzxwang/projects/def-jlerch/nzxwang/tools/TissueVision/2019-08-21_RESNET34-hcolumns_arcvenus_clusters.pkl --anatomical-name crop --count-name count --outline-name outlines --qc-fraction 0.2 --plane-resolution 0.05`.

I've found that Graham will limit you to about 500 jobs, so `--num-executors 500` is a good number. `--temp-dir deep_segment_temp` just tells the pipeline where to output temporary files during IOI segmentation. `--deep-segment-pipeline /home/nzxwang/projects/def-jlerch/nzxwang/tools/TissueVision/2019-08-21_RESNET34-hcolumns_arcvenus_clusters.pkl` is a [fastai](https://github.com/fastai/fastai) neural network that was probably trained by [Nick](https://github.com/nzxwang) for the IOI's of your project specifically. `--anatomical-name crop --count-name count --outline-name outlines` are just suffixes for names. `--qc-fraction 0.2` is what fraction of slices should also have qc images. `--plane-resolution 0.05` is the resolution of the final MINC volumes.

`TV_minc_recon.py` will write a convenience `TV_processed_slices.csv` file where each row corresponds to a slice, and a very important `TV_mincs.csv` file where each row corresponds to a brain; this file will be used for the next and last step of the pipeline.

# Segmenting the IOI MINC Volumes
The ultimate goal is to figure out how many IOI's are in each anatomical region. To do this, we first register the anatomical MINC volumes to one another to create a consensus average as per [MICe-lab's standard consensus average building registration pipeline](https://www.ncbi.nlm.nih.gov/pubmed/21279611). Then, the consensus average is registered towards the [Allen Brain Institute's Atlas](http://atlas.brain-map.org/). With this chain of registrations, we end up with a voxel-to-voxel correspondence between the labelled ABI Atlas and each of our IOI MINC volumes.

### `TVBM.py`
The name of this last part of the pipeline is inspired by `MBM.py`. Do `TVBM.py --csv-file TV_mincs.csv --num-executors 100 --pipeline-name Interesting_Project_build_model --lsq6-centre-estimation --init-model /home/nzxwang/projects/def-jlerch/nzxwang/tools/TissueVision/2019-04-02_TV-50-micron_rotated/tissue_vision_nlin3_50micron.mnc --lsq12-protocol /project/6001494/tools/protocols/linear/Pydpiper_default_lsq12_protocol.csv --atlas-target /project/6001494/nzxwang/tools/TissueVision/Allen-Brain/Allen_50micron_average.mnc --atlas-target-label /project/6001494/nzxwang/tools/TissueVision/Allen-Brain/Allen_50micron_labels.mnc --atlas-target-mask /project/6001494/nzxwang/tools/TissueVision/Allen-Brain/Allen_50micron_mask.mnc`.

There are 3 ways to do LSQ6 registration, which you can read about by doing `LSQ6.py --help`. `--lsq6-centre-estimation` is the fastest but makes the most assumptions about how well aligned your anatomical MINC volumes are with respect to the initial model. `--init-model /home/nzxwang/projects/def-jlerch/nzxwang/tools/TissueVision/2019-04-02_TV-50-micron_rotated/tissue_vision_nlin3_50micron.mnc` is the initial model. `--lsq12-protocol /project/6001494/tools/protocols/linear/Pydpiper_default_lsq12_protocol.csv` is just a common lsq12 protocol used for `MBM.py`. 

`--atlas-target /project/6001494/nzxwang/tools/TissueVision/Allen-Brain/Allen_50micron_average.mnc --atlas-target-label /project/6001494/nzxwang/tools/TissueVision/Allen-Brain/Allen_50micron_labels.mnc --atlas-target-mask /project/6001494/nzxwang/tools/TissueVision/Allen-Brain/Allen_50micron_mask.mnc` specify which atlas to register the consensus average to.

# Syncing Tips
Note that for rsync commands, [trailing backslashes on the source matter](http://qdosmsq.dunbar-it.co.uk/blog/2013/02/rsync-to-slash-or-not-to-slash/).

To sync all qc slices
`rsync --update --verbose --prune-empty-dirs --recursive --rsh ssh --include="*outlines.tif" --include='*/' --exclude='*' nzxwang@graham.computecanada.ca:/home/nzxwang/projects/def-jlerch/nzxwang/2019-09-04_isabel_AV/ /hpf/largeprojects/MICe/nwang/TissueVision/2019-09-04_isabel_AV`

To sync all registration qc images
`rsync --update --verbose --prune-empty-dirs --recursive --rsh ssh --include="*.jpg" --include="*average.mnc" --include="*avg_lsq12.mnc" --include="*nlin-3.mnc" --include='*/' --exclude='*' nzxwang@graham.computecanada.ca:/home/nzxwang/projects/def-jlerch/nzxwang/2019-09-04_isabel_AV/ /hpf/largeprojects/MICe/nwang/TissueVision/2019-09-04_isabel_AV`

To sync all MINC volumes required for statistical analysis
`rsync --update --verbose --prune-empty-dirs --recursive --rsh ssh --include="*_crop_stacked_isotropic_lsq6.mnc" --include="*_count_stacked_isotropic_res_to_*_crop_stacked_isotropic_lsq6.mnc" --include="Allen_50micron_labels_res_to_*_count_stacked_isotropic_res_to_*_crop_stacked_isotropic_lsq6.mnc" --include='*/' --exclude='*' --exclude="*_stacked" nzxwang@graham.computecanada.ca:/home/nzxwang/projects/def-jlerch/nzxwang/2019-09-04_isabel_AV/ /hpf/largeprojects/MICe/nwang/TissueVision/2019-09-04_isabel_AV`