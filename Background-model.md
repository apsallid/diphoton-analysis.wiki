# Bias study

In the past several different methods for estimating the bias of the choice of a background model were studied. 
In this first method we will use combine to generate and fit toys with the same and different functions. 

# First step : Generate and fit toys

We have developed scripts in the ParallelForCombine folder that performs the generation and fitting 

<details><summary>Recipe for the first step</summary>
<p>

```
#make some structure although the scripts will take care of that. 
for i in {2016,2017,2018}; do echo $i; 
mkdir -p output/${i}/combine_bias/plots; 
done;

You should open and inspect the scripts to alter them to your path. 

```
</p>
</details>

# Second step : Fit pulls and estimate the bias

The results of the previous step are now in `finaloutput` folder. The main code here is `Tools/bin/combine_bias_study.cc`

<details><summary>Recipe for the second step</summary>
<p>

```
export mainpath="/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis"

for year in 2017; do echo "combine_bias_study.exe ${year} "${mainpath}/output/${year}/combine_bias/finaloutput" "${mainpath}/output/${year}/combine_bias/plots" "; combine_bias_study.exe ${year} "${mainpath}/output/${year}/combine_bias/finaloutput" "${mainpath}/output/${year}/combine_bias/plots"; done;

for year in 2018; do echo "combine_bias_study.exe ${year} "${mainpath}/output/${year}/combine_bias/finaloutput" "${mainpath}/output/${year}/combine_bias/plots" "; combine_bias_study.exe ${year} "${mainpath}/output/${year}/combine_bias/finaloutput" "${mainpath}/output/${year}/combine_bias/plots"; done;

```
</p>
</details>

------------------------------------------------------------------------------



# Alternative bias study

We will give here details about the background model workflow. 

## First step : Define ansatz and true underline distributions

Initially, the dijet ansatz for the background parametrisation is chosen and 
the true underlying distribution is constructed by fitting the data events with alternative functional forms.

The alternative functions are a choice from a complete set of families of functions. They are picked 
so that they, as well as their higher order equivalents, are feasible representations of the background shape.
However, there are some criteria that should be satisfied:
* The number of parameters for each function should be small (2-3), since we will inevitably at some point have to be in high energy regions, where there aren't any data points.
* The goodness of the fit using χ2 (observed) should have a p-value > 1%.
* ΔNLL is constructed between the current and the previous order function. If the p-value below is more than 0.05, the current order function is assumed too flexible given the data and the procedure terminates having found the highest order suitable function (previous).

<details><summary>Recipe for the first step</summary>
<p>

```
#make some structure
for i in {2016,2017,2018}; do echo $i; 
mkdir -p output/${i}/bkg; 
done;

#First run the command below and run each model one by one 
#to get to the choices of the orders for each family function. 
#In the modelorder variable for the model under consideration first put the current 
#maximum order you are investigating and when finished put there the chosen order. 
#In short, choose the model, a high order (2 is good in most cases), check the results, 
#make the choice of order, put it in modelorder and rerun to have the final workspace to 
#throw the toys. Repeat for another model. 

export mainpath="/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis"

#Let's see a complete workflow
#We will run with order to 3, check results and if we end up with a choice we will rerun.
#If there is a tt_$year.txt file, delete it or move it, whatever it is needed. 
export mainpath="/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis"

# All models are 
# {"pow","Laurent","PowerLaw","Atlas","Exponential","VVdijet","expow","Expow","invpow","invpowlin","moddijet","dijet"}
# {"expow","Expow"}
rm tt_2016.txt tt_2017.txt tt_2018.txt

#Each category is run separately and the results are appended to tt_$year.txt file. 
#Either expand the year variable with all years in an array or just run each year 
#one by one to have better handle of the results. 
#EBEB
for year in 2016; do for themodel in {"pow","Laurent","PowerLaw","Atlas","Exponential","VVdijet","expow","invpow","invpowlin","moddijet","dijet"}; do echo bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 0; bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 0; cat output/$year/bkg/fTestResults_$year.txt >> tt_$year.txt; done; done;

#EBEE
for year in 2016; do for themodel in {"pow","Laurent","PowerLaw","Atlas","Exponential","VVdijet","expow","invpow","invpowlin","moddijet","dijet"}; do echo bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 1; bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 1; cat output/$year/bkg/fTestResults_$year.txt >> tt_$year.txt; done; done;

#After inspecting the results rerun with modelorder to the chosen one. Save the tt_$year.txt file or 
#write it in the tex file at once because we will delete it. 
rm tt_2016.txt tt_2017.txt tt_2018.txt

#===================================================================================
#2016 chosen
# EBEB: {"pow","Laurent","PowerLaw","Exponential","dijet"}
for year in 2016; do for themodel in {"pow","Laurent","PowerLaw","Exponential","dijet"}; do echo bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 0; bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 0; cat output/$year/bkg/fTestResults_$year.txt >> tt_$year.txt; done; done;

# EBEE: {"pow","Laurent","Exponential","VVdijet","dijet"}
for year in 2016; do for themodel in {"pow","Laurent","Exponential","VVdijet","dijet"}; do echo bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 1; bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 1; cat output/$year/bkg/fTestResults_$year.txt >> tt_$year.txt; done; done;

# Now, copy the root files with the bkg fit distributions to the datacard folder
# EBEB: {"pow","Laurent","PowerLaw","Exponential","dijet"}
for year in 2016; do for themodel in {"pow","Laurent","PowerLaw","Exponential","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEB_${year}.root datacards/."; cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEB_${year}.root datacards/.; done; done;

# EBEE: {"pow","Laurent","Exponential","VVdijet","dijet"}
for year in 2016; do for themodel in {"pow","Laurent","Exponential","VVdijet","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEE_${year}.root datacards/."; cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEE_${year}.root datacards/.; done; done;

#In the back up document analysis note you can put the results fit tex table, the final order choice table, 
the final alternative distributions to be used. Alter the following to your path

#Background plots 2016
# EBEB: {"pow","Laurent","PowerLaw","Exponential","dijet"}
for year in 2016; do for themodel in {"pow","Laurent","PowerLaw","Exponential","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_cat0_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/."; cp ${mainpath}/output/${year}/bkg/Bkg_cat0_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.;done; done;

# EBEE: {"pow","Laurent","Exponential","VVdijet","dijet"}
for year in 2016; do for themodel in {"pow","Laurent","Exponential","VVdijet","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_cat1_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/." ; cp ${mainpath}/output/${year}/bkg/Bkg_cat1_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.; done; done;

#It is nice to have all models finally chosen in one plot. This is done with the old bias_study.cc 
#code. Old in the sense of not using that for the bias study anymore, but the combine_bias_study.cc one. 
#So, for the all pdf models in one plot go and run only the first part of the bias_study.cc after you have 
#added on top the relevant year models. Then, alter also the modelorder in two places. 
# Inevitably, some arguments below are dummy.
for year in 2016; do echo "bias_study.exe ${year} "${mainpath}/output/${year}/bkg" "${mainpath}/output/bkg/biasfiles/${year}/finaloutput" expow 1 2 createJson"; bias_study.exe ${year} "${mainpath}/output/${year}/bkg" "${mainpath}/output/bkg/biasfiles/${year}/finaloutput" expow 1 2 createJson; done;

#You can find the output in output/${year}/bkg/Bkg_AllModels_CAT_${year}.png or the log ones. Copy them also to 
#the tex directory. 
for year in 2016; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEB_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/."; cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEB_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.; done;

for year in 2016; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEE_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/."; cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEE_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.; done;

#===================================================================================
#2017 chosen
#mv the tt_2017.txt to save it. 
rm tt_2017.txt
# EBEB: {"pow","Laurent","PowerLaw","Exponential","dijet"}
for year in 2017; do for themodel in {"pow","Laurent","PowerLaw","Exponential","dijet"}; do echo bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 0; bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 0; cat output/$year/bkg/fTestResults_$year.txt >> tt_$year.txt; done; done;

# EBEE: {"Laurent","Exponential","VVdijet","expow","dijet"}
for year in 2017; do for themodel in {"Laurent","Exponential","VVdijet","expow","dijet"}; do echo bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 1; bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 1; cat output/$year/bkg/fTestResults_$year.txt >> tt_$year.txt; done; done;

# Now, copy the root files with the bkg fit distributions to the datacard folder
# EBEB: {"pow","Laurent","PowerLaw","Exponential","dijet"}
for year in 2017; do for themodel in {"pow","Laurent","PowerLaw","Exponential","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEB_${year}.root datacards/."; cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEB_${year}.root datacards/.; done; done;

# EBEE: {"Laurent","Exponential","VVdijet","expow","dijet"}
for year in 2017; do for themodel in {"Laurent","Exponential","VVdijet","expow","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEE_${year}.root datacards/."; cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEE_${year}.root datacards/.; done; done;

#Background plots 2017
# EBEB: {"pow","Laurent","PowerLaw","Exponential","dijet"}
for year in 2017; do for themodel in {"pow","Laurent","PowerLaw","Exponential","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_cat0_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/."; cp ${mainpath}/output/${year}/bkg/Bkg_cat0_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.;done; done;

# EBEE: {"Laurent","Exponential","VVdijet","expow","dijet"}
for year in 2017; do for themodel in {"Laurent","Exponential","VVdijet","expow","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_cat1_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/." ; cp ${mainpath}/output/${year}/bkg/Bkg_cat1_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.; done; done;

#It is nice to have all models finally chosen in one plot. This is done with the old bias_study.cc 
#code. Old in the sense of not using that for the bias study anymore, but the combine_bias_study.cc one. 
#So, for the all pdf models in one plot go and run only the first part of the bias_study.cc after you have 
#added on top the relevant year models. Then, alter also the modelorder in two places. 
#Inevitably, some arguments below are dummy. 

for year in 2017; do echo "bias_study.exe ${year} "${mainpath}/output/${year}/bkg" "${mainpath}/output/bkg/biasfiles/${year}/finaloutput" expow 1 2 createJson"; bias_study.exe ${year} "${mainpath}/output/${year}/bkg" "${mainpath}/output/bkg/biasfiles/${year}/finaloutput" expow 1 2 createJson; done;

#You can find the output in output/${year}/bkg/Bkg_AllModels_CAT_${year}.png or the log ones. Copy them also to 
#the tex directory. 
for year in 2017; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEB_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/."; cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEB_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.; done;

for year in 2017; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEE_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/."; cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEE_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.; done;

#===================================================================================
#2018 chosen
#mv the tt_2018.txt to save it. 
rm tt_2018.txt
# EBEB: {"pow","Laurent","PowerLaw","Exponential","VVdijet","dijet"}
for year in 2018; do for themodel in {"pow","Laurent","PowerLaw","Exponential","VVdijet","dijet"}; do echo bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 0; bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 0; cat output/$year/bkg/fTestResults_$year.txt >> tt_$year.txt; done; done;

# EBEE: {"Laurent","PowerLaw","Exponential","VVdijet","invpowlin","dijet"}
for year in 2018; do for themodel in {"Laurent","PowerLaw","Exponential","VVdijet","invpowlin","dijet"}; do echo bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 1; bkgFit.exe $year "${mainpath}/input/trees" "${mainpath}/output/$year/bkg" $themodel 5 1; cat output/$year/bkg/fTestResults_$year.txt >> tt_$year.txt; done; done;

# Now, copy the root files with the bkg fit distributions to the datacard folder
# EBEB: {"pow","Laurent","PowerLaw","Exponential","VVdijet","dijet"}
for year in 2018; do for themodel in {"pow","Laurent","PowerLaw","Exponential","VVdijet","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEB_${year}.root datacards/."; cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEB_${year}.root datacards/.; done; done;

# EBEE: {"Laurent","PowerLaw","Exponential","VVdijet","invpowlin","dijet"}
for year in 2018; do for themodel in {"Laurent","PowerLaw","Exponential","VVdijet","invpowlin","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEE_${year}.root datacards/."; cp ${mainpath}/output/${year}/bkg/bkg_${themodel}_EBEE_${year}.root datacards/.; done; done;

#Background plots 2018
# EBEB: {"pow","Laurent","PowerLaw","Exponential","VVdijet","dijet"}
for year in 2018; do for themodel in {"pow","Laurent","PowerLaw","Exponential","VVdijet","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_cat0_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/."; cp ${mainpath}/output/${year}/bkg/Bkg_cat0_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.;done; done;

# EBEE: {"Laurent","PowerLaw","Exponential","VVdijet","invpowlin","dijet"}
for year in 2018; do for themodel in {"Laurent","PowerLaw","Exponential","VVdijet","invpowlin","dijet"}; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_cat1_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/." ; cp ${mainpath}/output/${year}/bkg/Bkg_cat1_${themodel}*_${year}.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.; done; done;

#It is nice to have all models finally chosen in one plot. This is done with the old bias_study.cc 
#code. Old in the sense of not using that for the bias study anymore, but the combine_bias_study.cc one. 
#So, for the all pdf models in one plot go and run only the first part of the bias_study.cc after you have 
#added on top the relevant year models. Then, alter also the modelorder in two places. 
# Inevitably, some arguments below are dummy.
for year in 2018; do echo "bias_study.exe ${year} "${mainpath}/output/${year}/bkg" "${mainpath}/output/bkg/biasfiles/${year}/finaloutput" expow 1 2 createJson"; bias_study.exe ${year} "${mainpath}/output/${year}/bkg" "${mainpath}/output/bkg/biasfiles/${year}/finaloutput" expow 1 2 createJson; done;

#You can find the output in output/${year}/bkg/Bkg_AllModels_CAT_${year}.png or the log ones. Copy them also to 
#the tex directory. 
for year in 2018; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEB_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/."; cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEB_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.; done;

for year in 2018; do echo "cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEE_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/."; cp ${mainpath}/output/${year}/bkg/Bkg_AllModels_EBEE_${year}*.png /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/document/AN-18-234/figures/BackgroundModel/${year}/.; done;


```
</p>
</details>

## Second step : Bias study - Toys

Since more functions than the one we choose (dijet) describe the background, the question we should 
ask is : are we underestimating the number of events with this choice? To be on the safe side, we will 
increase the uncertainty on the mean number of estimated background events by introducing a bias factor. 
Furthermore, the background model will be modified to include an additional term which has the same distribution as the signal that hypothesis being tested. 
With the true underlying distribution h(mγγ) at hand, we will throw unbinned toy experiments corresponding to number of events which are expected on data for the relevant luminosity from h(mγγ). For each of the toy experiments, an unbinned maximum likelihood fit is performed to obtain the dijet function and the number of predicted bkg events. This number is compared with h(mγγ) in several mass windows and the pull test statistic is constructed, |median( Nfit – Ntrue )/σfit |<0.5 . 

<details><summary>Recipe for the second step</summary>
<p>

```
The main code is bias_study.cc . The first time we are going to run it, we should go to the 
models vector and put there all the models we have chosen from the first step. We will create 
the json file that will contain the number of events based on the true underlying distribution 
h(mγγ) for all mass windows. In the below first run many arguments are dummy, even the structure doesn't 
exist yet. Essentially, only the createJson argument is important.

export mainpath="/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis"

for year in 2017; do echo "bias_study.exe ${year} "${mainpath}/output/${year}/bkg" "${mainpath}/output/bkg/biasfiles/${year}/finaloutput" Expow 1 2 createJson"; bias_study.exe ${year} "${mainpath}/output/${year}/bkg" "${mainpath}/output/bkg/biasfiles/${year}/finaloutput" Expow 1 2 createJson; done;

Now that we have the windows norm json file we will read it and proceed to throw and fit toys using some 
scripts to sent them to condor. But first put analyzebiasaftertoys to false, comment out all the models in the models vector and recompile. There are two options at the moment. One is to run the test command below to see that things work. 

for year in 2017; do echo "bias_study.exe ${year} "${mainpath}/output/${year}/bkg" "${mainpath}/output/${year}/bkg/biasfiles/finaloutput" Expow 1 2 readJson"; bias_study.exe ${year} "${mainpath}/output/${year}/bkg" "${mainpath}/output/${year}/bkg/biasfiles/finaloutput" Expow 1 2 readJson; done;

Another option is to create the jobs that will throw and fit the toys. You should open and inspect the 
scripts to alter them to your path. 

#First create them. 
./createBias_multiplejobs_advanced.csh
#Then send them. 
./sendBiasJobs.csh
#Once finished, merge them 
./mergeBiasJobs.csh

The test command with the above scripts is something like
/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/Parallel/setupBias.sh 1 1 2017 /afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/output/2017/bkg Laurent 97001

```
</p>
</details>

## Third step : Bias study - Modify pull test statistic

If the criterion above, |median( Nfit – Ntrue )/σfit |<0.5 , is not met, the pull test statistics is modified as follows: |median( Nfit – Ntrue )/(σfit + bias term)|<0.5 . The quantity that should be parametrized is the difference of the estimated events between the dijet choice and the alternative models. This is done by going in each window and finding the difference Nfit – Ntrue and dividing it by the window energy range, so to end up with |Nfit - Ntrue|/GeV. Now, by inspecting this graph, a function is defined such that none of 
the points stands above that curve. So, this function gives the maximum difference of estimated events per GeV. Going back to each window the integral of that function will give the desired difference between the dijet choice and the alternative models.    

<details><summary>Recipe for the third step</summary>
<p>

```
Put analyzebiasaftertoys to true, then choose the models you merged and put them in the models vector and recompile. In this way, only the analyzeBias function will run. 


```
</p>
</details>

