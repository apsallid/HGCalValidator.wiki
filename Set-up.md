# Set up

The setup in this page is successful for the case of analysis of ntuples. If you want to 
make a production it is inefficient and extra lines should be added. 

You can click below to see and follow the set up recipe. This shouldn't take long. 
The input file comes from photons of 100 GeV shoot in front of HGCAL and not from the vertex 
avoiding all subdetectors before HGCAL. It targets 120 um silicon cells in front of the electromagnetic 
part of the calorimeter (CE-E).   

<details><summary>Set up recipe</summary>
<p>

```
#Log in lxplus7 and create a folder that will be your working area.
#Give it a meaningful name related to your work. 
mkdir YourFolder
cd YourFolder
#At the moment of writing these instructions this is the latest 
#available CMSSW version.
cmsrel CMSSW_12_3_0_pre6
cd CMSSW_12_3_0_pre6/src
cmsenv
# The new package
git clone git@github.com:apsallid/HGCalValidator
# For the style of the plots
cp /afs/cern.ch/work/a/apsallid/public/HGCal/rootlogon.C .
# This is the input file needed for the exercise. 
cp /afs/cern.ch/work/a/apsallid/public/HGCal/hgc.root .
# Compile. Ignore warnings of unused variables, will fix that sooner or later.  
scram b -j 8




```
</p>
</details>




