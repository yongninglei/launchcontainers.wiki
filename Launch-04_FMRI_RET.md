# Introduction to launch prf pipelines

FMRI RET analysis is with 3 containers: prfprepare, prfanalyze, and prfresult.

## To launch the prfprepare:

- Input:

    - prfprepare.json
       
        To generate the prfprepare.json for batch processing, use the code `gen_subses_json.py` to generate the `task_sub-xx_ses-xx.json` under 
       `code/prfprepare_jsons`

        Inside the prfprepare.json, the fmriprep and freesurfer directories were being specified

        - fMRIprep dir

            The finished fMRIprep with this very specific folder structure: 
     
            **` BIDS/derivatives/fmriprep/analysis-beforeMar05_US/`** 
        
            Of course, you can create a symlink, but the data structure for prfprepare needs to be like this

        - freesurfer dir

            The freesurfer dir needs to be:

            **`BIDS/derivatives/fmriprep/analysis-beforeMar05_US/sourcedata/freesurfer`**

            If you create a symbolic link and store the freesurfer dir somewhere else, the storage needs to have write permission because prfprepare will generate ROI from neuropythy

    - stimuli.mat
       
        stimuli.mat (example: `IT_CB_tr-2_duration-300sec_flickfreq-8Hz_size-1024pix_maxEcc-9deg_barWidth-3deg_letsize-50.mat`
) is from the experiment PC under `toolboxes/BCBLViennaSoft/images`, remembered to download it and put it under the `BIDS/sourcedata/stimuli`

    - ret_log.mat

        ret_log.mat (example: `sub-02_ses-06_task-retRW_run-01_params.mat -> 20250306T144440.mat`) is from the experiment PC under `toolboxes/BCBLViennaSoft/measurementlaptop/log`, remembered to upload them, put it under `BIDS/sourcedata/sub-xx/ses-xx`, and run `prepare_prf/prepare_prf_log.py` to create a symbolic link to the ret_log.mat with a BIDS-like name



- output

    - A prepared BIDS-like sub-/ses-/func dir stores the atlas, bold, and events.tsv with the timing (from log.mat) and stimuli information (from stimuli.mat), example `BIDS/derivatives/prfprepare/analysis-01/sub-02/ses-02/func`




       

