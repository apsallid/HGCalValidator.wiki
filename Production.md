## Introduction

The instructions in this section can be read before the analysis relevant sections, however maybe it is better to first finish the 
analysis instructions to have an idea of what it is saved in the root trees. The production exercise here first is devoted to the 
simple production workflow. There is also a more complicated workflow that uses the two basic scripts, `launchProduction.sh` and `produceSkeletons_D88_NoSmear_noPU.sh`, but there is no need to go there for 1000 events, especially if the thread option is on. However, when someone wants to make a resolution plot, then a number of samples of different energies should be produced, while if there is an extra need for shooting at 
various areas of the detector, then things start to be very difficult. So, at the end we will come back and describe the complicated workflow in detail. 

Keep in mind that this runs the `HGCalValidator` package, so it is assumed that you have checked [HGCalAnalysis_cfi.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/HGCalAnalysis_cfi.py) and set what kind of information you want to be saved. 
It is recommended not to save all objects but only the ones you want to work with since for a large amount of events, for example 1000 events, 
the output file will be large and more difficult to work with. So, if you want to work with `LayerClusters`, keep [doLayerClustersTree](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/HGCalAnalysis_cfi.py#L48) to `True` and all other to `False`. If on the other hand, you wish to 
work with the calibration of the reconstructed hits, switch [doLayerClustersTree](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/HGCalAnalysis_cfi.py#L48) to `False`, and make [doSimClustersTree](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/HGCalAnalysis_cfi.py#L43) `True`. 

## Set up

Although, it is not necessary and a single working area can be used for both production and analysis, we will start fresh. So, 

<details><summary>Set up recipe</summary>
<p>

```
#Log in lxplus7 and create a folder that will be your working area.
#Give it a meaningful name related to your work. 
mkdir YourProductionFolder
cd YourProductionFolder
#At the moment of writing these instructions this is the latest 
#available CMSSW version.
cmsrel CMSSW_12_3_0_pre6
cd CMSSW_12_3_0_pre6/src
cmsenv
git cms-addpkg Validation/Configuration
#Add HGCalAnalysis to the sequence. It could be added to an ntuple step after the reco step
#but for the moment we will do it like this in an ugly way. 
cp /afs/cern.ch/work/a/apsallid/public/HGCal/hgcalSimValid_cff.py Validation/Configuration/python/.
# The new package
git clone git@github.com:apsallid/HGCalValidator
# Compile. Ignore warnings of unused variables, will fix that sooner or later.  
scram b -j 8

```
</p>
</details>

## Final output ntuples

It's time for `runTheMatrix.py` tool, which is the official, easiest and safer way to run simulation, digitization and reconstruction in CMS. Check [here](https://hgcal.web.cern.ch/GettingStarted/) for some info. The first decision we need to take is which geometry to use. The one we work is `D88`, as you have seen already from the analysis instructions. Then, we should decide whether we need to shoot from the vertex or we want to avoid all detectors before HGCAL and just shoot in front of HGCAL. Below we will go through both options. Finally, as an example here we will produce electrons of 100 GeV energy. 

<details><summary>Production recipe</summary>
<p>

```
# By now you should have set up your working area.  
# With the command below we print only normal (no DD4HEP) D88 workflows without PU. 
runTheMatrix.py -n -w upgrade |  grep -v PU | grep D88 | grep -v DD
# In case we want the electron from the vertex workflow we do 
runTheMatrix.py -n -w upgrade |  grep -v PU | grep D88 | grep -v DD| grep SingleElectron
#Let's pick workflow 39402.0 with electron of pt 35 GeV (no energy samples). Observe the dryRun option below 
#since we do not want to run it with the default settings.  
runTheMatrix.py -w upgrade -l 39402.0 -t 8 --dryRun
#Go to the newly created file and open cmdLog. In each line add the no_exec option and change the 
#-n option to run the amount of events you wish to run e.g. 1000 events for us. So, do : 
cmsDriver.py SingleElectronPt35_pythia8_cfi  -s GEN,SIM -n 1000 --conditions auto:phase2_realistic_T21 --beamspot HLLHC --datatier GEN-SIM --eventcontent FEVTDEBUG --geometry Extended2026D88 --era Phase2C17I13M9 --relval 9000,100 --no_exec --fileout file:step1.root  --nThreads 8
cmsDriver.py step2  -s DIGI:pdigi_valid,L1TrackTrigger,L1,DIGI2RAW,HLT:@fake2 --conditions auto:phase2_realistic_T21 --datatier GEN-SIM-DIGI-RAW -n 1000 --eventcontent FEVTDEBUGHLT --geometry Extended2026D88 --era Phase2C17I13M9 --no_exec --filein  file:step1.root  --fileout file:step2.root  --nThreads 8
cmsDriver.py step3  -s RAW2DIGI,L1Reco,RECO,RECOSIM,PAT,VALIDATION:@phase2Validation+@miniAODValidation,DQM:@phase2+@miniAODDQM --conditions auto:phase2_realistic_T21 --datatier GEN-SIM-RECO,MINIAODSIM,DQMIO -n 1000 --eventcontent FEVTDEBUGHLT,MINIAODSIM,DQM --geometry Extended2026D88 --era Phase2C17I13M9 --no_exec --filein  file:step2.root  --fileout file:step3.root  --nThreads 8

```
</p>
</details>

At this point you should have 3 files: 

* SingleElectronPt35_pythia8_cfi_GEN_SIM.py 

The first one is responsible for simulation. Open it and ask for electrons of E 100 GeV. To do this go to the generator fragment (line 95 at this workflow) and change MaxPt -> MaxE and MinPt -> MinE and for values ask to start from 99.99 GeV to 100.01 GeV. This not exact 100 GeV is coming from an old danger not renewing the random seed if this was exact, but it is not true any more. However, to be on the safe side we keep this range. Is there anything you need to change? Do you want 
to shoot at a different eta (maybe 1.99->2.01?), maybe produce some samples in a number of different etas or energies? Just make your 
choice and continue. I suggest also to put AddAntiParticle = cms.bool(False) to just shoot one electron per event. Finally, instead of 
the "Pythia8PtGun", change to "Pythia8EGun"

* step2_DIGI_L1TrackTrigger_L1_DIGI2RAW_HLT.py 

Keep this file unchanged. It is the one that is responsible for the digitization. 

* step3_RAW2DIGI_L1Reco_RECO_RECOSIM_PAT_VALIDATION_DQM.py

This is the reco step that is responsible for running the reconstruction (among other) step and it is in this step that our new `HGCalValidator` package will be run. Open the file and add in line 267, just after the customization of processes comment, the lines below to save our new `hgc.root` ntuple root tree. Of course, if you do a production you should remember at the end to rename the root file with a meaningful name, avoiding to overwrite things. You should add: 

<details><summary>Add these lines in reco step config file</summary>
<p>

```
process.TFileService = cms.Service(
    "TFileService",
    fileName = cms.string("hgc.root"),
    closeFileFast = cms.untracked.bool(True)
)

```
</p>
</details>

Now, you are ready to run the 3 scripts: 

<details><summary>Run</summary>
<p>

```

time cmsRun SingleElectronPt35_pythia8_cfi_GEN_SIM.py
time cmsRun step2_DIGI_L1TrackTrigger_L1_DIGI2RAW_HLT.py
time cmsRun step3_RAW2DIGI_L1Reco_RECO_RECOSIM_PAT_VALIDATION_DQM.py
#Choose a name to avoid overwriting your root file. 
mv hgc.root hgc_E100GeV_eta2p0_fromvertex.root

```
</p>
</details>

It should take some time for 1000 events. For me it took ~ 54 minutes. That's why there is a more complicated production workflow, 
especially for 10000 events, so that we can submit to condor these as individual jobs.  

In case you want to work with electrons in front of HGCAL you should look for the `closeby` gun. That is, 

```
runTheMatrix.py -n -w upgrade |  grep -v PU | grep D88 | grep -v DD| grep CloseBy |grep CE_E
runTheMatrix.py -w upgrade -l 39495.0 -t 8 --dryRun
```

At this point you can follow along the same lines as the previous case of the gun from the vertex. 
However, keep in mind that this is already an energy gun, so adjust `EnMin`, `EnMax`. 
Don't forget to ask for electrons (`PartID 11` instead of the default `22` with photons). Also, keep in 
mind that eta variable is not working here by default, so put `ControlledByEta` to `True` to add the desired eta range. 
Otherwise, you should adjust `R` and `z` to shoot at a specific radius and `z` distance from vertex. 

## Working with condor

In this subsection we move to `condor`. At some point we will be asked to produce resolution/linearity 
plots. For this to happen we will have to produce samples of various energies, namely 
`E = [2,3,5,8,10,15,30,50,80,100,120,150,180,200,250,300,400,500] GeV`, or even samples of for different particles. Therefore, it becomes clear that the complexity explodes and we have to run all these samples in parallel. We use `condor` for this task and the relevant code is in the `HGCalProduction` folder. 

There are 5 scripts that needs your attention: `production_withdeltas.py`, `SubmitHGCalPGun.py`, `launchProduction.sh`, `launchProduction_Resol.sh`, `produceSkeletons_D88_NoSmear_noPU.sh` and `SubmitFileGSD.sh`. These are under the `scripts` and `python` directories in the `HGCalProduction` folder. 

The `production_withdeltas.py` is a wrapper around the basic script, which is `SubmitHGCalPGun.py`. `SubmitHGCalPGun.py` creates the jobs, configs and all the structure and sent the jobs to condor. Condor needs a `.sh` script and this is the `SubmitFileGSD.sh`. 

The `production_withdeltas.py` is used to loop through a number of energies (or pt or deltas but you won't need that) so that we do not have to give `SubmitHGCalPGun.py` each time for a different energy. However, we will have also samples 
depending on the position of the particle gun. This is why we use `launchProduction.sh`. It uses `production_withdeltas.py` for a number of different particle gun positions, which is necessary for example for the rechit calibration we are performing in HGCAL DPG. However, for the resolution plot I created `launchProduction_Resol.sh`, which is the same as `launchProduction.sh`, but for 
only one position of the gun, as you can see by opening the file and inspecting the `R` and `z` values.

A newcomer may at first be disappointed by the complexity of the procedure, but it really deserves the trouble, since this is essentially the same workflow for anything someone wants to do in CMSSW.  Be sure to check the scripts for my username and change to yours. 

### Set up

Below you can see the full recipe for creating ntuples of different energies. We will need some 
extra staff with respect to the setup you run in [Set up](https://github.com/apsallid/HGCalValidator/wiki/Set-up)
webpage, similar to the set up we did above this subsection. 

<details><summary>Setup for condor</summary>
<p>

```

#Log in lxplus7 and create a folder that will be your working area.
#Give it a meaningful name related to your work. 
mkdir YourProductionFolder
cd YourProductionFolder
#At the moment of writing these instructions this is the latest 
#available CMSSW version.
cmsrel CMSSW_12_3_0_pre6
cd CMSSW_12_3_0_pre6/src
cmsenv
git cms-addpkg Validation/Configuration
#Add HGCalAnalysis to the sequence. It could be added to an ntuple step after the reco step
#but for the moment we will do it like this in an ugly way. 
cp /afs/cern.ch/work/a/apsallid/public/HGCal/hgcalSimValid_cff.py Validation/Configuration/python/.
# The new package
git clone git@github.com:apsallid/HGCalValidator
# Compile. Ignore warnings of unused variables, will fix that sooner or later.  
scram b -j 8
# The location to run the scripts and launch production is here
cd $CMSSW_BASE/src/HGCalValidator/HGCalProduction/python/
# If you want to change the scripts, you should compile from the src area so that 
# the scripts can be copied. If you don't, you will think that you are running 
# with the updated configuration, but you will be running with the old one. 
# So, be careful not to waste time and always compile if you touch anything 
# from the src directory. 
produceSkeletons_D88_NoSmear_noPU.sh
# Now you are ready to launch the production. 
# Inspect each line when running the GSD. Check for my username. I think there is no reason 
# for more that 10000 events. Even with 1000 you may be satisfied. When you feel that 
# everything is in place, go up to the src directory and compile so that the 
# new script is copied. 
cd $CMSSW_BASE/src
scram b -j 8
cd $CMSSW_BASE/src/HGCalValidator/HGCalProduction/python/
launchProduction_Resol.sh GSD
#Now, wait. Then when GSD finishes check so that you have the correct date 
#on the top of launchProduction_Resol.sh. When ready run the RECO step. 
launchProduction_Resol.sh RECO

```
</p>
</details>





