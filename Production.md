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


