# Introduction to launch prf pipelines

FMRI RET analysis is with 3 containers: prfprepare, prfanalyze, and prfresult.

## To launch the prfprepare:

- Input:

    - BIDS sub-/ses- dir

         For some reason, the prfprepare is reading the BIDS sub- ses- dir, so the task name should be consistent.

    - prfprepare.json
       
         To generate the prfprepare.json for batch processing, use the code `prepare_prf/01_prepare_prf_subses_json.py` to generate the `task_sub-xx_ses-xx.json` under `code/prfprepare_jsons`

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

        ret_log.mat (example: `sub-02_ses-06_task-retRW_run-01_params.mat -> 20250306T144440.mat`) is from the experiment PC under `toolboxes/BCBLViennaSoft/measurementlaptop/log`, remembered to upload them, put it under `BIDS/sourcedata/sub-xx/ses-xx`, and run `prepare_prf/02_prepare_prf_log.py` to create a symbolic link to the ret_log.mat with a BIDS-like name



- output

    - A prepared BIDS-like sub-/ses-/func dir stores the atlas, bold, and events.tsv with the timing (from log.mat) and stimuli information (from stimuli.mat), example `BIDS/derivatives/prfprepare/analysis-01/sub-02/ses-02/func`



## To launch the prfanalyze-vista:

Once the prfprepare is successfully finished, things for prfanalyze are easy, just need to prepare the task-specific JSON file, in the JSON file specify the subjectName, sessionName, tasks, and the pipeline will run. 

The only note is that the prfanalyze takes a long time on CPU computing, for 2 runs, it will take 12 hours more or less.

- Input 

    - task_prfanalyze.json 

       Use `prepare_prf/01_prepare_prf_subses_json.py` to generate it

       In the JSON, it will have only one task, prfprepare analysis name, and sub and ses name.

       An example JSON looks like this:

>        # cat code/prfanalyze-vista_jsons/retRW_sub-02_ses-07.json 
> {
>     "subjectName": "02",
>     "sessionName": "07",
>     "tasks": "retRW",
>     "isPRFSynthData": false,
>     "options": {
>         "prfprepareAnalysis": "01",
>         "model": "one gaussian",
>         "grid": false,
>         "wsearch": "5",
>         "detrend": 1,
>         "keepAllPoints": false,
>         "numberStimulusGridPoints": 101
>     },
>     "stimulus": {
>         "stimulus_diameter": 18
>     }

## To launch the prfresult:

It is not working so well in DIPC because some X-11 dependencies are not installed correctly. I simply moved everything back to BCBL and ran prfresult there. 

- Input 

    - prfresult.json

      The JSON is generated as the prfprepare.json, it is for all tasks, and uses the `prepare_prf/01_prepare_prf_subses_json.py`
    
       
# Special note for writing some fields in all JSON

## JSON writing

In some of the JSONs, we might want to write multiple sessions or tasks in the field, the general rules are:

1. To have multiple sessions, do this: "[02, 03, 04]" (the "" needs to be outside of the [] list)
    This is particularly for prf-analyze and prf-prepare

2. For prfresult: both "[bar ,wedge]" and ["bar", "wedge"] should be working

## rename for word_center session

There is a `prepare_prf/rename_fixret_fname.sh` script for renaming the BIDS, and fMRIprep task- filed, because the sequence task field was the same for all session, right now it is manual, it should be automatic, it should be able to read from BIDS/sourcedata/vistadisplog, and rename the corresponding part automatically, will generate the code in the future.
