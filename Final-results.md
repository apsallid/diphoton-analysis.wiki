In this page we give instructions on how to get to the final results. You should at this point have finished with the background and signal model. 

## First step : Create the datacard

You should have already created the datacards folder since the signalNorm.cc code puts the signal 
workspaces there. You will also need the background models root files, not only the chosen one but also the 
alternative truth models that describe the data. 

<details><summary>Recipe for the first step</summary>
<p>

```

export mainpath="/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis"

mkdir datacards

#For now the chosen models are the ones below
for year in 2017; do for themodel in {"Laurent","Exponential","Expow","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_${year}.root datacards/."; cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_${year}.root datacards/.; done; done;

for year in 2018; do for themodel in {"Exponential","invpow","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_${year}.root datacards/."; cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_${year}.root datacards/.; done; done;

#Run
makeDatacardRes.exe 2017 grav

```
</p>
</details>

## Second step : Standard checks

We follow the procedure mentioned [here](https://twiki.cern.ch/twiki/bin/viewauth/CMS/HiggsWG/HiggsPAGPreapprovalChecks).

 


<details><summary>Recipe for the second step</summary>
<p>

```
#make some structure
mkdir -p FinalResults/StandardChecks


```
</p>
</details>


## Third step : Yiels, limits and final results

Prefer to have a directory for all the results in the datacards directory. 

<details><summary>Recipe for the third step</summary>
<p>

```
#make some structure
mkdir FinalResults


```
</p>
</details>


