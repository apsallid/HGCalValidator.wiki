## Introduction

In this section we will go through the relevant scripts that read the input root file. You should first check the 
[Input](https://github.com/apsallid/HGCalValidator/wiki/Input) section before proceeding to this one. 

The code responsible for the analysis is written in python and dataframes are used. When running SimCluster objects we 
are using the RDataFrame technology, which is by far superior with the multithreading feature. However, for 
LayerCluster that we will be working here, simple pandas dataframes will do, that is up to 1000 events. 
When reaching 10000 events someone should move to RDataFrame, just following the example in the SimClusters relevant function. 

As mentioned in the main [README](https://github.com/apsallid/HGCalValidator/blob/master/README) file, we have followed the basic/official HGCAL ntuple tools, which at the moment are unmaintained. 
They provide many helpful python functions so that we can easily access/loop through branches of ROOT trees, which aren't simple 
numbers but C++ objects. For example, when looping through LayerClusters there are simple integer/float branches but there are also 
C++ vectors to save all recostructed hits of a LayerCluster. These loops are performed easily thanks to specific functions [here](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/NtupleDataFormat.py). 

## The basic script

The basic script is [monitorHGCAL.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/monitorHGCAL.py). Go through the basic options [here](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/monitorHGCAL.py#L22-L31) to understand each one. 
In order to run this succesfully, the set up recipe in the [Set up](https://github.com/apsallid/HGCalValidator/wiki/Set-up) section should be run first. 

To run through LayerClusters tree in the input ROOT file, first create the output PerLayer directory and then use [monitorHGCAL.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/monitorHGCAL.py):
 
```
mkdir -p output_dir/PerLayer
time python3 HGCalValidator/HGCalAnalysis/python/monitorHGCAL.py --input hgc.root --object LayerClusters --maxEvents -1 --verbosityLevel 2 --output output_test --outDir output_dir --genEnergy 100
```

The time command will print at the end the time passed in seconds until the script finishes. Observe we have migrated to python3. Then, there is the path to the script. Now, `input` option contains the input root file. `object` is the object we want to run to and it is set to LayerClusters. Other objects that someone could run are SimClusters, ticlTrackstersMerge (the tracksters from all iterations merged), ticlSimTracksters, TrackstersAssociators. 
`maxEvents` is set to -1, meaning we want to run through all events. `verbosityLevel` is set to 2 for maximum print out and debugging, so that we know what is happening in each stage of running. The plots will be in the folder you have specified in `outDir` option. It is a good practice to name this output folder with a meaningful name so that you know what particle with what energy was used, since you may have different samples/input root files and you don't want to miss/overwrite anything. Finally, `genEnergy` is the energy in GeV of the input sample, which here is 100, that means 100 GeV. 

## Diving deeper

The basic script described in the previous subsection depends on two other scripts, [hgcalHelpers.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHelpers.py) and [hgcalHistHelpers.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHistHelpers.py). Both contain much more material than the one we will cover here reaching even directed graphs, so feel free to browse through them when you finished with this section. 

[hgcalHelpers.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHelpers.py) needs the functions defined in [hgcalHistHelpers.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHistHelpers.py), so let's start from that. 
When working with LayerClusters [analyzeLayerClusters](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/monitorHGCAL.py#L73-L74)
is the basic function which can be found in [here](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHelpers.py#L130), that is in [hgcalHelpers.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHelpers.py). Due to the work done behind the scenes by [NtupleDataFormat.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/NtupleDataFormat.py), we can easily loop through the events and create the dataframes in these [lines](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHelpers.py#L221-L227). In case you wish to switch to RDataFrame check the SimCluster example in the same file a few lines above [here](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHelpers.py#L103-L105). We have explained the meaning of each of the variables saved in the LayerClusters dataframes in the [Input](https://github.com/apsallid/HGCalValidator/wiki/Input) section. 

[hgcalHistHelpers.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHistHelpers.py) contains, along with helpful histogram functions, [layerClusterPlots](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHelpers.py#L231) which is responsible for producing all the Layclusters plots in the output directory you specified above. Very basic manipulations of the dataframes are performed to create a list with the desired values to be histogrammed. Then, using histValue1D we save the png of the histogram. 

## Plots

Let's place here a plot and try to explain how it is created. So, below we place `sumLCeneOverEgen.png`.

![](https://apsallid.web.cern.ch/apsallid/output_forChinZhen/sumLCeneOverEgen.png)

 You can find the code responsible for this plot in [these lines](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHistHelpers.py#L831-L842) and below ![](https://apsallid.web.cern.ch/apsallid/plotexample.png)

After the standard dataframe selection and grouping, we create a numpy array with the generated energy of equal length as the clustered energy. We always flatten the arrays to end up with 1D easier objects and then taking advantage of the power of the numpy arrays we just divide to get to the desired result. `histValue1D` is used all the time and deserves a minute of your time to understand it. It takes as input a list, while it's second argument `histDict_sumLCene` is a dictionary with the tag (here it is "sumLCeneOverEgen") as the key. So, we could use everywhere the same dictionary without fear of overwriting since the key will be different, however, we don't follow this and most of the time we create a new dictionary. The rest of the options should be easier to understand. Finally, you should have the `histPrintSaveAll` line, since otherwise there will be no file written in your output folder. 

## Task

In this task you are asked to plot the shower depth variable. To accomplish this you will need a new file, which you will be provided. 
This new file contains an extra branch in the LayerClusters tree called `matbudget`, which for each LayerCluster it saves the amount of 
material budget in front of its layer, not including the active (Silicon or Scintillator) but only the passive materials. This refers only 
to HGCAL, no material budget due to detectors in front of HGCAL (Tracker/MTD/Cabling/Services etc.) is taken into account. It is a file 
generated using the official material budget plots of HGCAL, which can be run following instructions in the HGCAL 
website [here](https://hgcal.web.cern.ch/MaterialBudget/MaterialBudget/).  

The procedure you should follow to accomplish this task is: 

* Copy the new file to your `src` area

```
cd $CMSSW_BASE/src
cmsenv
cp /afs/cern.ch/work/a/apsallid/public/HGCal/hgc_with_matbudget.root . 
```

* Go to the [hgcalHelpers.py](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHelpers.py) file in your [analyzeLayerClusters](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/monitorHGCAL.py#L73-L74) function and add the 
`matbudget` variable to the per LayerCluster dataframe (not the per RecHit one), so that you can treet it as a per LayerCluster variable. 

* Now, that you have the amount of material budget in front of each layer go to the [layerClusterPlots](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/python/hgcalHelpers.py#L231) and create the shower depth plot. The shower depth is defined as 

![](https://apsallid.web.cern.ch/apsallid/showerdepth.png)

`n` is the total number of layers. Essentially, the total energy in each layer `i` is 
weighted by the amount of accumulated material budget in front of `i`. 
Both these factors are available in the dataframe through `matbudget` and `energy`. Make a new column `showerdepth`, export it to a 1D numpy array and plot it. Finally, also plot the normalized shower depth `t/<t>`. 




