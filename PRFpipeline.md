# PRFpipeline Workflow Documentation

## Overview

The PRFpipeline was built by @garikoitz and @dlinhardt (see also [fMRIat](https://github.com/fMRIat)). The pipeline consists of three containers: **prfprepare**, **prfanalyze-vista**, and **prfresults**, and is implemented based on the [vistasoft-PRFmodel](https://github.com/vistalab/PRFmodel).

The PRFpipeline itself is already well designed and works reliably when run on individual subjects. However, the daily standard operating procedure (SOP) can be somewhat exhausting. This motivated the inclusion of a *pre-prfprepare* workflow to mitigate data organization issues and bridge the gap between raw data organization and the PRFpipeline.

Briefly, **prfprepare** takes the following inputs: subject (`sub`), session (`ses`), log files, fMRIPrep-preprocessed BOLD data, and FreeSurfer outputs. It produces surface-based ROI masks, copy preprocessed BOLD time series and averaged BOLD data, as well as `events.tsv` files. This workflow helps organize the data and correctly match log files to the corresponding BOLD runs, thereby avoiding common processing errors.


---

## Data Structure Requirements

### 1. Vistadisp Logs

**Location:** `BIDS/sourcedata/vistadisplog/`
```
vistadisplog/
└── sub-XX/
    └── ses-XX/
        └── 20250718xxxxx.mat
```

**Contents:**
- Stimulus name
- Acquisition date/time
- Experimental parameters
- Inside of .mat: stimuli timing info

### 2. Stimuli Files

**Location:** `BIDS/sourcedata/stimuli/`

Contains visual stimuli presented to participants during PRF experiments.

### 3. fMRIPrep Preprocessed Data

**Location:** `BIDS/derivatives/fmriprep/analysis-XXX/`

**Required files per run:**
- `sub-XX_ses-XX_task-ret*_run-X_hemi-L_space-fsnative_bold.func.gii`
- `sub-XX_ses-XX_task-ret*_run-X_hemi-R_space-fsnative_bold.func.gii`
- Corresponding `.json` sidecar files

**⚠️ Special Requirement:**

Standard BIDS structure uses `BIDS/derivatives/fmriprep-nameXXX/`, but the PRF pipeline expects `BIDS/derivatives/fmriprep/analysis-nameXXX/`.

**Solution:** Create symbolic link
```bash
cd BIDS/derivatives
ln -s fmriprep-nameXXX fmriprep/analysis-nameXXX
```

### 4. FreeSurfer Data

**Location:** `BIDS/derivatives/fmriprep-nameXXX/sourcedata/freesurfer/`

**⚠️ Special Requirement:**

Actual FreeSurfer directory is at `BIDS/derivatives/freesurfer/`, but PRF pipeline expects it under fMRIPrep's sourcedata.

**Solution:** Create symbolic link
```bash
cd BIDS/derivatives/fmriprep-nameXXX/sourcedata
ln -s ../../freesurfer freesurfer
```

### 5. Custom Labels

**Location:** `freesurfer/fsaverage/customLabel/`

Surface ROI label files for analysis.

---

## Complete Directory Structure
```
BIDS/
├── sourcedata/
│   ├── vistadisplog/
│   │   └── sub-XX/
│   │       └── ses-XX/
│   │           └── 20250718xxxxx.mat
│   └── stimuli/
│       └── [stimulus files]
│
└── derivatives/
    ├── freesurfer/
    │   └── fsaverage/
    │       └── customLabel/
    │           └── [label files]
    │
    └── fmriprep/
        └── analysis-XXX/  [symlink or actual]
            ├── sub-XX/
            │   └── ses-XX/
            │       └── func/
            │           ├── *_hemi-L_space-fsnative_bold.func.gii
            │           ├── *_hemi-L_space-fsnative_bold.json
            │           ├── *_hemi-R_space-fsnative_bold.func.gii
            │           └── *_hemi-R_space-fsnative_bold.json
            │
            └── sourcedata/
                └── freesurfer/  [symlink to ../../freesurfer]
```

---

## prfprepare Container

### Input

Configuration JSON specifying:
-   "subjects": "all",  # `subject ID`
-   "sessions": "all", # `session ID`
-   "tasks": "all",  # `task ID`
-   "etcorrection": false,  # `if use eyetracker`
-   "force": false, # `if overwrite`
-   "custom_output_name": "",
-   "fmriprep_legacy_layout": false, # `if use legacy layout, this is not BIDS format, it is a hardcoded format`
-   "forceParams": "",
-   "use_numImages": false,
-   "config":
       - "analysisSpace": "fsnative",
      - "average_runs": false, # `usually it's true to improve SNR`
      - "output_only_average": false,
      - "rois": "all",
      - "atlases": "all",
      - "fmriprep_analysis": "01", # `fmriprep analysis name`
      - "output_all_frames": false

- "verbose": true



### PRFprepare processing

1. **Generate surface ROI masks** in individual subject space
1. **Find and copy** (or average) BOLD data from fMRIPrep
1. **Create `events.tsv`** files for downstream analysis

### Output

1. Surface ROI masks (individual space)
1. Organized BOLD data
1. Event timing files (`evelts.tsv`)

---

## pre-PRFprepare Workflow

### Step 1: Organize Data
```bash
# Set base directory
BASEDIR="/path/to/BIDS"

# Create symbolic links for fMRIPrep structure
cd $BASEDIR/derivatives
ln -s fmriprep-25.1.4 fmriprep/analysis-25.1.4

# Create symbolic link for FreeSurfer
cd fmriprep-25.1.4/sourcedata
mkdir -p sourcedata
ln -s ../../freesurfer freesurfer
```

### Step 2: Validate Data
```bash
# Check consistency across all modalities
python check_prf_consistency.py \
    --bids $BASEDIR/BIDS \
    --fmriprep $BASEDIR/derivatives/fmriprep/analysis-25.1.4
```
this will read vistadisplog, use date time to check the date time for bold.nii.gz in BIDS(this is not needed in principle, but because PRFprepare uses pybids, so need to make sure both BIDS and fmriprep dir are valud) and in fMRIprep.

### Step 3: Run prfprepare

---

## Validation Checklist

Before running the PRF pipeline, ensure:

- [ ] Vistadisp logs exist for all sessions
- [ ] Stimuli files are present
- [ ] fMRIPrep outputs complete (both hemispheres + JSONs + with correct task name)
- [ ] FreeSurfer symlink created
      - [ ] Custom labels created in fsaverage space
- [ ] Symbolic links created correctly
- [ ] Task names match across vistadisplog and BIDS

---

## Troubleshooting

### Task Name Mismatches

If vistadisp logs show `retfixFF` but BIDS has `retFF`, use the validation script to identify mismatches:

### Missing fMRIPrep Outputs

### Broken Symbolic Links

Verify links are created correctly:
```bash
ls -la derivatives/fmriprep/analysis-25.1.4/sourcedata/freesurfer
ls -la derivatives/fmriprep/analysis-25.1.4
```

---

## Related Tools

- **BIDS Integrity Checker**: Validate NIfTI and JSON files
- **PRF Task Validator**: Check consistency between vistadisp logs and BIDS
- **fMRIPrep Output Checker**: Verify all required surface files exist