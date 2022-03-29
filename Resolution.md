# Resolution 

In order to proceed to this section you should first have finished the [Production](https://github.com/apsallid/HGCalValidator/wiki/Production) section so that you have in a 
specific folder the trees to fit and produce the resolution/linearity plot. 

The script is [HGCalAnalysis/test/performance.C](https://github.com/apsallid/HGCalValidator/blob/master/HGCalAnalysis/test/performance.C). Due to the 
fact that we have the rootlogon.C on the src directory, we will run it from its location, that is the `test` directory. Inspect the 
performance function and change the arguments accordingly, so that they point to your tree files. Then, just run 

```
cd $CMSSW_BASE/src/HGCalValidator/HGCalAnalysis/test
root.exe performance.C
```

I use `root.exe` because it avoids the graphic display, however it prints information on the screen. Below you can see how the 
resolution and linearity plots looks like for the `reconstructable_energy` using the latest dEdx weights and regional e/m factors for the 
V16 (D88) HGCAL geometry scenario (47 layers) with `CE_E_Front_120um` closeby photon samples. `reconstructable_energy` is defined as the sum of all matched rechits (with simhits via detid) energy times fraction over CaloParticle's energy. Of course, the plots needs axis labels, better style and fit to get constant and stochastic term, but this is how it looks at the moment. 

![Linearity](https://apsallid.web.cern.ch/apsallid/linearity_outofthebox.png)

![Resolution](https://apsallid.web.cern.ch/apsallid/resolution_outofthebox.png)


