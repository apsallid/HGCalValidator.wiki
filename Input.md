The objects that this package monitors are: Reconstructed hits, LayerClusters, Tracksters, CaloParticles, SimTracksters from CaloParticles (so called Linking) and SimTracksters from LayerClusters that have at least one simulated hit matched (so called Pattern recognition). 

The reconstructed hits in each layer of HGCAL are clustered together using the CLUE algorithm, to produce the so called LayerClusters (LCs). You can find [here](https://hgcal.web.cern.ch/Reconstruction/Tutorial/#hgcal-layer-clustering) more about CLUE. So, LCs are 2D objects, which are the basic building blocks of the HGCAL reconstruction, TICL. You can find out more about TICL [here](https://hgcal.web.cern.ch/Reconstruction/TICL/). The input to TICL are the LCs, while the output is the so called Tracksters (=tracks like clusters). A [Trackster](https://hgcal.web.cern.ch/Reconstruction/Tutorial/#ticl-tracksters) is a collection of LCs and a 3D object. 

In this exercise we will be working with LCs. In the input file you will find the following variables: 

| Variables | Description |
|:----------|:------|
|*EventId* | An integer starting from 0 to keep track of which event we are processing.| 