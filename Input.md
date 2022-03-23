The objects that this package monitors are: Reconstructed hits, LayerClusters, Tracksters, CaloParticles, SimTracksters from CaloParticles (so called Linking) and SimTracksters from LayerClusters that have at least one simulated hit matched (so called Pattern recognition). 

The reconstructed hits in each layer of HGCAL are clustered together using the CLUE algorithm, to produce the so called LayerClusters (LCs). You can find [here](https://hgcal.web.cern.ch/Reconstruction/Tutorial/#hgcal-layer-clustering) more about CLUE. So, LCs are 2D objects, which are the basic building blocks of the HGCAL reconstruction, TICL. You can find out more about TICL [here](https://hgcal.web.cern.ch/Reconstruction/TICL/). The input to TICL are the LCs, while the output is the so called Tracksters (=tracks like clusters). A [Trackster](https://hgcal.web.cern.ch/Reconstruction/Tutorial/#ticl-tracksters) is a collection of LCs and a 3D object. 

The input file is a sample that contains photons of 100 GeV shot in front of the CE-E part of HGCAL targeting 120 um silicon cells. It uses the `closeby` particle gun with the runThematrix workflow `39496.0`. To understand better what this means check the generation page in the HGCAL website [here](https://hgcal.web.cern.ch/Generation/) and the Quick Start page [here](https://hgcal.web.cern.ch/GettingStarted/), but don't follow the setup, we have our own in this exercise. 

Workflow `39496.0` uses the D88 geometry, which contains the latest V16 (or C17 yes, many names but they are the same) HGCAL geometry scenario with 47 layers per endcap. The D88 is a general name characterizing the whole CMS. To find out about what D88 and other scenarios contain check [here](https://github.com/cms-sw/cmssw/blob/master/Configuration/Geometry/README.md#phase-2-geometries). 

In this exercise we will be working with LCs (later when the calibration part will be ready I will update with the extra variables): 

| Variables | Description |
|:----------|:------|
|*EventId* | An integer starting from 0 to keep track of which event we are processing.| 
|*EventIdFromFile* | Another variable to track down an event but may not start from 0 coming from the id().event() method [here](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/interface/HGCalInfo.h#L73) | 
|*id* | An integer number starting from 0 to know which layercluster (LC) we are working with. 
|*trackster_id* | If there is a trackster related to the LC we are working with, then this is the trackster's id, an integer number starting from zero. If there isn't any then this has 9999 value. 
|*eta, phi, pt, energy, x, y, z* | LC's eta, phi, pt, energy, x, y, z. Remember CMS units are cm and GeV. 
|*layer* | The layer number in which the LC is belonging. As can be seen from the definition [here](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/interface/HGCalInfo.h#L827-L828) it starts from 0 and ends at 100 in the HGCAL V14 geometry as well as for previous geometry scenarios where the total number of layers in each HGCAL endcap is 50. So, we start from -z and 0 is the first layer (layer 1), then we go counting up to 49 for layer 50 of -z. Then, 50 stands for layer 1 of +z up to 99 for layer 100 of +z. In HGCAL V16 geometry scenario (latest at the moment of writing these notes) total number of layers is 47. So layer start from 0 and goes up to 93 to count a total of 94 layers in both endcaps. 
|*nhitCore* | A counter of the reconstructed hits in a layerCluster with fraction 1. For the concept of fraction. It is logical to assume that in a specific cell more than one simulated hits will contribute to the related reconstructed hit energy. If there is only one the fraction is 1. 
|*nhitAll* | The total number of reconstructed hits related to the LC under study. 
|*rechitSeed* | The seed recostructed hit, that is the hit with the most energy. Through this integer we can find it in the collection of all rechits of the LC. 
|*lClusHits* | DetId is a general CMS concept with an unsigned int that characterizes a single cell of an active material of a detector, so that we know where exactly in real space our hit (reco or sim) is located. 
|*rechit_eta, rechit_phi, rechit_pt, rechit_energy, rechit_x, rechit_y, rechit_z, rechit_time* | Self explained properties of the recostructed hit. Remember CMS units are cm, GeV and ns. 
|*rechit_uncalib_energy* | This is the uncalibrated reconstructed hit energy in number of MIPs. Check [here](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/interface/HGCalInfo.h#L851-L852) for the basic method that access the uncalibrated rechits collection. If you want to know more on how we end up with MIPs, check [here](https://hgcal.web.cern.ch/HitCalibration/hitCalibration/). |
|*rechit_thickness* | There are 3 silicon thicknesses, 120 um, 200 um and 300 um, while for scintillator -1 is used. In this way we know what kind of rechit we are dealing with. 
|*rechit_layer* | The layer of the rechit. 
|*rechit_wafer_u* | The u coordinate of the wafer the rechit belongs to. 
|*rechit_wafer_v* | The v coordinate of the wafer the rechit belongs to. 
|*rechit_cell_u* | The u coordinate of the rechit. 
|*rechit_cell_v* | The v coordinate of the rechit. 
|*rechit_isHalf* | if the cell is a half cell it is true. A number of different cells exist and other methods is better to be used if someone is interested about other kinds.  
|*rechit_flags* | Characterize the rechit according to the related fraction. See [here](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/interface/HGCalInfo.h#L859-L868) |. 
|*rechit_layerclusterid* | The id of the LC the rechit belongs to. 
