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

#You can find the chosen models from the background section of the wiki 
#where we copy files in the datacards folder. 

for year in 2017; do for themodel in {"Laurent","Exponential","Expow","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_${year}.root datacards/."; cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_${year}.root datacards/.; done; done;

for year in 2018; do for themodel in {"Exponential","invpow","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_${year}.root datacards/."; cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_${year}.root datacards/.; done; done;

#Run
for year in {"2016","2017","2018"}; do echo "makeDatacardRes.exe ${year} grav"; makeDatacardRes.exe ${year} grav; done;

#We also need the full Run2 datacard and for this we use the combine machinery. 
combineCards.py grav_kMpl001_dijet_2016.dat grav_kMpl001_dijet_2017.dat grav_kMpl001_dijet_2018.dat > grav_kMpl001_dijet_fullRun2.dat
combineCards.py grav_kMpl01_dijet_2016.dat grav_kMpl01_dijet_2017.dat grav_kMpl01_dijet_2018.dat > grav_kMpl01_dijet_fullRun2.dat
combineCards.py grav_kMpl02_dijet_2016.dat grav_kMpl02_dijet_2017.dat grav_kMpl02_dijet_2018.dat > grav_kMpl02_dijet_fullRun2.dat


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

For the observed and expected limits we use the AsymptoticLimits method of combine (more info [here](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/part3/commonstatsmethods/#asymptotic-frequentist-limits)). 

We have a dedicated script for the limit plot: `loopAllMassPoints.csh`. Open and 
choose the number of mass points to use. After running finishes, one directory `AsymptoticLimits/${year}/${signal}` will contain all the combine output files and 
`finalResults_${signal}_${coupling}_${year}.txt` file will contain all the necessary info for the limit plot. 
To produce the plot we have the script `plotLimit.C`.

For the observed and expected significance or p-value we use the Significance method of combine (more info [here](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/part3/commonstatsmethods/#asymptotic-significances)).

The same script is used (`loopAllMassPoints.csh`), but you should open it and add to `methods` variable `ObsSignificance` and `ExpSignificance`. 

<details><summary>Recipe for the third step</summary>
<p>

```
#make some structure
mkdir -p FinalResults/Limits

#Then, run (will take some time depending on the mass points number)
#2017 RS
./loopAllMassPoints.csh 2017 grav kMpl001
./loopAllMassPoints.csh 2017 grav kMpl01
./loopAllMassPoints.csh 2017 grav kMpl02
#2018 RS
./loopAllMassPoints.csh 2018 grav kMpl001
./loopAllMassPoints.csh 2018 grav kMpl01
./loopAllMassPoints.csh 2018 grav kMpl02
#Full Run2 RS
./loopAllMassPoints.csh fullRun2 grav kMpl001
./loopAllMassPoints.csh fullRun2 grav kMpl01
./loopAllMassPoints.csh fullRun2 grav kMpl02

#To produce the plot run the command with the above output txt file as input :
export mainpath="/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis"

mkdir Limits
cd Limits

# Full Run2 RS
plotLimit.exe "${mainpath}/datacards/FinalResults/combineJobs13TeV/fullRun2/grav/kMpl001/AsymptoticLimits/All/finalResults" kMpl001 fullRun2 "${mainpath}/datacards/FinalResults/Limits" grav
plotLimit.exe "${mainpath}/datacards/FinalResults/combineJobs13TeV/fullRun2/grav/kMpl01/AsymptoticLimits/All/finalResults" kMpl01 fullRun2 "${mainpath}/datacards/FinalResults/Limits" grav
plotLimit.exe "${mainpath}/datacards/FinalResults/combineJobs13TeV/fullRun2/grav/kMpl02/AsymptoticLimits/All/finalResults" kMpl02 fullRun2 "${mainpath}/datacards/FinalResults/Limits" grav

#2017 RS
plotLimit.exe "${mainpath}/datacards/FinalResults/combineJobs13TeV/2017/grav/kMpl001/AsymptoticLimits/All/finalResults" kMpl001 2017 "${mainpath}/datacards/FinalResults/Limits" grav
plotLimit.exe "${mainpath}/datacards/FinalResults/combineJobs13TeV/2017/grav/kMpl01/AsymptoticLimits/All/finalResults" kMpl01 2017 "${mainpath}/datacards/FinalResults/Limits" grav
plotLimit.exe "${mainpath}/datacards/FinalResults/combineJobs13TeV/2017/grav/kMpl02/AsymptoticLimits/All/finalResults" kMpl02 2017 "${mainpath}/datacards/FinalResults/Limits" grav


#For the observed and expected significance run the same script as above but open and edit as mentioned. 
#We do not wish to give this as an extra argument so that the user open and inspect the scripts. 
#So, go to `${mainpath}/datacards/FinalResults` and merge the output. We need `combineHarvester.py` and 
#`makeCombinePlots.py` from the Hgg group. 

#merge 
./combineHarvester.py --hadd combineJobs13TeV

#make dedicated directory to hold results for each method. e.g
mkdir ObsSignificance
cd ObsSignificance

#make plot
#2017 RS
../makeCombinePlots.py -m pval -f "${mainpath}/datacards/FinalResults/combineJobs13TeV/2017/grav/kMpl001/ObsSignificance/All/All.root" -c 1 -s 1 -w 2 -x 500,2900 -y 1e-4,1 -n Observed -t '41.527 fb^{-1} (13TeV)' -o pval13TeV_observed_kMpl001 -b --coupling kMpl001 
../makeCombinePlots.py -m pval -f "${mainpath}/datacards/FinalResults/combineJobs13TeV/2017/grav/kMpl01/ObsSignificance/All/All.root" -c 1 -s 1 -w 2 -x 500,2900 -y 1e-4,1 -n Observed -t '41.527 fb^{-1} (13TeV)' -o pval13TeV_observed_kMpl01 -b --coupling kMpl01 
../makeCombinePlots.py -m pval -f "${mainpath}/datacards/FinalResults/combineJobs13TeV/2017/grav/kMpl02/ObsSignificance/All/All.root" -c 1 -s 1 -w 2 -x 500,2900 -y 1e-4,1 -n Observed -t '41.527 fb^{-1} (13TeV)' -o pval13TeV_observed_kMpl02 -b --coupling kMpl02 


```
</p>
</details>


