For the official ntuple production the instructions in the main [README.md](https://github.com/cms-exotica-diphotons/diphoton-analysis/blob/master/README.md) file should be followed. The instructions in this part are focused on the analysis of those ntuples. Due to an access problem related to the CMSSW version (CMSSW_9_4_13 was problematic, one of the latest IBs is working perfectly), we couldn't run directly on Chris's output files. Apart from that, the access at least at CERN site is really slow. That's why we copied them on our eos area using xrdcp (see the [Parametric signal model](https://github.com/apsallid/diphoton-analysis/wiki/Parametric-signal-model) first step). Also, for these studies that the whole reconstruction is being done, there is no problem to move to a different more recent release. Furthermore, since we are going to use combine in order to produce the final results we are going to set up an area that is recommended by the [higgs combine tool](http://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/). 

We started with the apsallid:resdiphoton branch with a first iteration that could only run on 2017 data and RS signal samples. Then, we did a major clean up of the code and generalize it to be able to run through all years (2016,2017,2018) and all signal samples (RS and Heavy Higgs). This latest work is in apsallid:resana branch. We will try to put this code in master at some time in the future. 

<details><summary>Signal Normalization recipe</summary>
<p>

```
#log in lxplus7
export SCRAM_ARCH=slc7_amd64_gcc700
cmsrel CMSSW_10_2_13
cd CMSSW_10_2_13/src
cmsenv
#The combine package (always check for the latest recommendations)
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
#The diphoton repository
#git clone git@github.com:cms-exotica-diphotons/diphoton-analysis  
#We will make a branch to contain the resonant analysis that until it 
#will be merged to master, it should always be up to date with master. 
git checkout -b resana

cd $CMSSW_BASE/src/HiggsAnalysis/CombinedLimit
git fetch origin
git checkout v8.0.1
cd -
scramv1 b clean; scramv1 b # always make a clean build

```
</p>
</details>



