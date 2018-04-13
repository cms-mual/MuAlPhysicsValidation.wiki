# Analyzer

## Create FileList:

**If it is your first time, compile**

```bash
scram b -j 8
```

In Create_Input.sh, supply your inputDir and name for filelist:

```bash
Folder="/store/group/alca_muonalign/ZMM_10_1_0_pre3_ideal_9M_2018_realisitic_2018_bad_step1/crab_ZMM_10_1_0_pre3_ideal_9M_2018_realistic_bad_step2_v2_full_reco_v2/180412_205117/"
fileTXT="MuAlRefit_ZMM_10_1_0_pre3_ideal_9M_2018_realisitic_2018_bad_list.py"
```

You can find your inputDir easily:

```bash
ls -lrt /eos/cms/store/group/alca_muonalign
```
Try running locally:

```bash
. analyzer891.sh
```

Then run:

```bash
. Create_Input.sh
```

## Create Jobs:

Make a new Dir:

```bash
mkdir MuAlRefit_MYSTUDY
```

```bash
cd MuAlRefit_MYSTUDY
cp ../$FILELIST$ .
cp ../muAlAnalyzer_Data_cfg.py .
cp ../createJobs.py .
python createJobs.py $FILELIST$ $N_JOBS$
```
FILELIST is the one you created and N_JOBS is the job splitting you want to use; recommend N_JOBS ~800 jobs and to remain in the range [500-900] jobs.

Now you can submit the jobs:

```bash
source submit.sh
```