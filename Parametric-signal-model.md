The creation of the parametric signal model requires passing through a number of steps. Here 
we will describe each one. 

## First step : Prepare trees

The structure of the output files by the official diphoton-analysis is not the desired one for performing the parametric signal fit with RooFit. RooFit needs a tree-branch structure where the branch must be the variable we want to import. Apart from that, it is helpful to include the GenDiphoton variables in a single tree than to have them in a separate one (tree or file). For this reason, we restructure the input files using the prepareTrees.cc code. In this code, the selection is applied and the final trees are normalized to 1/fb leaving the final normalization for the signalNorm.cc code that will be described in another wiki page. 

We need to work with the RS spin 2 and Heavy Higgs spin 0 samples. For later, we will need data, so 
we will produce these trees also. 

Initial files can be copied from Chris by strictly setting up a latest ib area. First find the path e.g:  
```
xrdfs cmseos.fnal.gov ls -l /store/user/cawest/diphoton/969aff9/EGamma/                                                          
```
and then copy them in this style:

<details><summary>Copy files and make structure</summary>
<p>

```
# Test your grid certificate
grid-proxy-init -debug -verify
# Are you a member of the CMS VO? 
voms-proxy-init -voms cms --valid 168:00

mkdir /eos/cms/store/user/apsallid/exodiphoton/Data2017 

mkdir /eos/cms/store/user/apsallid/exodiphoton/Data2018

mkdir /eos/cms/store/user/apsallid/exodiphoton/Data2016

#It seems that it is faster to copy them one by one. It still needs patience though.

#2016

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2016B-17Jul2018_ver2-v1__MINIAOD/191204_035607/Run2016B_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2016/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2016C-17Jul2018-v1__MINIAOD/191204_035636/Run2016C_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2016/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2016D-17Jul2018-v1__MINIAOD/191204_035709/Run2016D_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2016/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2016E-17Jul2018-v1__MINIAOD/191204_035739/Run2016E_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2016/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2016F-17Jul2018-v1__MINIAOD/191204_035805/Run2016F_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2016/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2016G-17Jul2018-v1__MINIAOD/191204_035827/Run2016G_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2016/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2016H-17Jul2018-v1__MINIAOD/191204_035845/Run2016H_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2016/.


#2017
xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2017B-31Mar2018-v1__MINIAOD/191204_035400/Run2017B_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2017/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2017C-31Mar2018-v1__MINIAOD/191204_035423/Run2017C_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2017/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2017D-31Mar2018-v1__MINIAOD/191204_035439/Run2017D_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2017/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2017E-31Mar2018-v1__MINIAOD/191204_035516/Run2017E_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2017/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/DoubleEG/crab_DoubleEG__Run2017F-31Mar2018-v1__MINIAOD/191204_035540/Run2017F_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2017/.


#2018 
#2018 A
xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018A-17Sep2018-v2__MINIAOD/191115_212609/Run2018A_v2_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018A-17Sep2018-v2__MINIAOD/191115_212609/Run2018A_v2_1.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018A-17Sep2018-v2__MINIAOD/191115_212609/Run2018A_v2_2.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018A-17Sep2018-v2__MINIAOD/191115_212609/Run2018A_v2_3.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018A-17Sep2018-v2__MINIAOD/191115_212609/Run2018A_v2_4.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018A-17Sep2018-v2__MINIAOD/191115_212609/Run2018A_v2_5.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.


#2018 B
xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018B-17Sep2018-v1__MINIAOD/191115_212444/Run2018B_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018B-17Sep2018-v1__MINIAOD/191115_212444/Run2018B_v1_1.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018B-17Sep2018-v1__MINIAOD/191115_212444/Run2018B_v1_2.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.


#2018 C
xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018C-17Sep2018-v1__MINIAOD/191115_212505/Run2018C_v1_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018C-17Sep2018-v1__MINIAOD/191115_212505/Run2018C_v1_1.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018C-17Sep2018-v1__MINIAOD/191115_212505/Run2018C_v1_2.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.



#2018 D
xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018D-22Jan2019-v2__MINIAOD/191115_212527/Run2018D_v2_0.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018D-22Jan2019-v2__MINIAOD/191115_212527/Run2018D_v2_1.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018D-22Jan2019-v2__MINIAOD/191115_212527/Run2018D_v2_2.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018D-22Jan2019-v2__MINIAOD/191115_212527/Run2018D_v2_3.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018D-22Jan2019-v2__MINIAOD/191115_212527/Run2018D_v2_4.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018D-22Jan2019-v2__MINIAOD/191115_212527/Run2018D_v2_5.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018D-22Jan2019-v2__MINIAOD/191115_212527/Run2018D_v2_6.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018D-22Jan2019-v2__MINIAOD/191115_212527/Run2018D_v2_7.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.

xrdcp root://cms-xrd-global.cern.ch//store/user/cawest/diphoton/969aff9/EGamma/crab_EGamma__Run2018D-22Jan2019-v2__MINIAOD/191115_212527/Run2018D_v2_8.root /eos/cms/store/user/apsallid/exodiphoton/Data2018/.
```
</p>
</details>

Now that we have the input we can prepare structure of directories to hold the files in our setup area (`CMSSW_10_2_13` at this moment). 
```
mkdir -p $CMSSW_BASE/src/diphoton-analysis/input/trees
```

We are ready to run the main code for this step. It takes as arguments the region, the year and 
the output directory. Due to the fact that sampleList.hh loads a lot of 
samples not needed for this step you can uncomment them and each time leave only initRSG, initHeavyHiggs and the data) and recompile. 

<details><summary>Run the main code for this step</summary>
<p>

```
prepareTrees.exe BB 2016 "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input"
prepareTrees.exe BE 2016 "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input"
prepareTrees.exe BB 2017 "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input"
prepareTrees.exe BE 2017 "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input"
prepareTrees.exe BB 2018 "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input"
prepareTrees.exe BE 2018 "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input"
cd input/
source haddsamples.sh #it will merge the signal files, data are done by hand. 
```
</p>
</details>

Finally, the files will be under the `$CMSSW_BASE/src/diphoton-analysis/input/trees` folder. Depending on your space in eos and afs feel free to delete the *.root files, that were used to produce the ones in the tree directory. But, it is really small both in size and in numbers. 

## Second step : Fit response and gen distribution 

Now that we have the input in the format we want, we can continue to the core of the work. Second step is to
fit the response distribution of the reduced mass and the generator level shape with a Double Crystal Ball
function. The reduced mass is defined as the difference between the reconstructed diphoton mass in the
event and the true mass of the event.

The main code is prepareWorkspaces.cc . It will read in the trees from the previous step and will produce workspaces for each input sample that contains the fitted Double Crystal Ball functions to the response and the gen level distributions.

It takes as arguments the year, the path to input signal samples, the path to output workspaces and the name of the signal wanted to process (if `all` it will run through all samples). Since the output workspaces will be used later, we put them in "input/YEAR/workspaces",while the 
relevant fits for the reduced mass in "input/YEAR/responsefcnfit" and for the generated mass "input/YEAR/mgen". 
There will also be two files with the fits results. 

In more detail, AddSigData will create the datasets with the appropriate variables (massReduced, mgg,
mggGen) for all categories plus one for the full data without categorization. Then, sigModelResponseFcnFit will 
fit the reduced mass for each sample and sigModelGenFcnFit performs the generated mass fit. For the moment, for 
the generated mass fit the total data are fitted here without categorization. 

Due to many samples it will take some time to run the recipe below. That's why, I create a machinery to run jobs and sent to condor like in the bkg bias studies. 
<details><summary>Recipe for second step</summary>
<p>

```
#make some structure
mkdir -p input/{2016,2017,2018}/workspaces
mkdir -p input/{2016,2017,2018}/responsefcnfit
mkdir -p input/{2016,2017,2018}/mgen

#The commands below will take long time to run. 
prepareWorkspaces.exe 2017 "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input/trees" "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input" all

prepareWorkspaces.exe 2018 "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input/trees" "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input" all

#To speed up things, study the scripts, change to your username and path and only then run them
#Create the jobs
./createSignalJobs.csh
#Sent them to condor
./sendSignalJobs.csh

#Let's make the txt files to see how the fits performed. 
./gatherfitresults.csh

#To easily check all plots put them in a www area
for i in {2016,2017,2018}; do echo $i; 
mkdir -p /eos/user/a/apsallid/www/exodiphotons/$i
mkdir -p /eos/user/a/apsallid/www/exodiphotons/$i/slides
cp input/$i/resp_fits_$i.txt /eos/user/a/apsallid/www/exodiphotons/$i/.; 
cp input/$i/gen_fits_$i.txt /eos/user/a/apsallid/www/exodiphotons/$i/.; 
#cp -r input/$i/mgen /eos/user/a/apsallid/www/exodiphotons/$i/.; 
#cp -r input/$i/responsefcnfit /eos/user/a/apsallid/www/exodiphotons/$i/.;
cp /eos/user/a/apsallid/www/exodiphotons/index.php /eos/user/a/apsallid/www/exodiphotons/$i/.; 
cp /eos/user/a/apsallid/www/exodiphotons/index.php /eos/user/a/apsallid/www/exodiphotons/$i/mgen/.; 
cp /eos/user/a/apsallid/www/exodiphotons/index.php /eos/user/a/apsallid/www/exodiphotons/$i/responsefcnfit/.; 
cp /eos/user/a/apsallid/www/exodiphotons/index.php /eos/user/a/apsallid/www/exodiphotons/$i/slides/.; 
#Usually I show a plot or two in the slides 
cp input/$i/responsefcnfit/RSGraviton_responsefcnfitcb_cat*_M1250_k_001*.png /eos/user/a/apsallid/www/exodiphotons/$i/slides/.; 
cp input/$i/responsefcnfit/GluGluSpin0_responsefcnfitcb_cat*_M1250_k_1p4*.png /eos/user/a/apsallid/www/exodiphotons/$i/slides/.; 
cp input/$i/mgen/GluGluSpin0_mgen_cat*_M1250_k_1p4*.png /eos/user/a/apsallid/www/exodiphotons/$i/slides/.; 
cp input/$i/mgen/RSGraviton_mgen_cat*_M1250_k_001*.png /eos/user/a/apsallid/www/exodiphotons/$i/slides/.; 
done
```
</p>
</details>

## Third step : Convolution and closure test

The next step is to make the convolution of the response and the gen level shape, fit it with a double crystal ball function and make an Asimov dataset from that function. For that task the code is prepareShapes.cc .

It reads the workspaces created in the previous step that contain the fit functions of the response and the generator diphoton mass. Then, the sigModelShapeFcnFit function is responsible for the convolution, throwAsimov for creating/throwing the Asimov dataset and asimovDatasetFcnFit for the fit of that dataset.

It takes as arguments the year, the input signal samples path, the path to input workspaces from the previous step and the path where the output workspaces will be placed. A txt file is created with info on the individual fits to the asimov dataset. 

<details><summary>Recipe for third step</summary>
<p>

```
#make some structure
for i in {2016,2017,2018}; do echo $i; 
mkdir -p output/${i}/FinalConvShapes; 
mkdir -p output/${i}/workspaces; 
prepareShapes.exe $i "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input/trees" "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input/$i/workspaces" "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/output/$i/workspaces" all
done

#Or if you want to run them year by year
prepareShapes.exe 2017 "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input/trees" "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input/2017/workspaces" "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/output/2017/workspaces" all 

#Beware to put 2018 in all places below
prepareShapes.exe 2018 "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input/trees" "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/input/2018/workspaces" "/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis/output/2018/workspaces" all

for i in {2016,2017,2018}; do echo $i; 
#Copy some for the slides
mkdir -p /eos/user/a/apsallid/www/exodiphotons/$i/slides;
cp /eos/user/a/apsallid/www/exodiphotons/index.php /eos/user/a/apsallid/www/exodiphotons/$i/slides/.; 
cp output/${i}/FinalConvShapes/RSGraviton_mreco_cat*_M1250_k_001*.png /eos/user/a/apsallid/www/exodiphotons/$i/slides;
cp output/${i}/FinalConvShapes/GluGluSpin0_fitasimov_cat*_M1250_k_0p014*.png /eos/user/a/apsallid/www/exodiphotons/$i/slides;
done

```
</p>
</details>

## Fourth step : Final Shapes

Finally, we are ready to build the parametric signal model. The relevant code is prepareParametricShape.cc . The basic function is plotAllSignalsAsimov. From the previous step workspaces, it will read the final double Crystal Ball function and :
- Compute the FWHM for each category.
- Compute all double Crystal Ball parameters for each mass (mean,sigma, αL/R , nL/R) and category.
- Fit all the DCB parameters with a polynomial function with mX as the only independent variable.
- Create final_shape for each category and each width hypothesis.
  
Plots will be saved for all the tasks in the above procedure in output/YEAR/FinalParametricShape/plots . To have a better view, we will run one year and coupling each time. 

<details><summary>Recipe for fourth step</summary>
<p>

```
#make some structure
for i in {2016,2017,2018}; do echo $i; 
mkdir -p output/${i}/FinalParametricShape/workspaces; 
mkdir -p output/${i}/FinalParametricShape/plots; 
mkdir -p /eos/user/a/apsallid/www/exodiphotons/$i/FinalParametricShape;
cp /eos/user/a/apsallid/www/exodiphotons/index.php /eos/user/a/apsallid/www/exodiphotons/$i/FinalParametricShape;
done;

export mainpath="/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis"

#2017
#RS
prepareParametricShape.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "kMpl001"
prepareParametricShape.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "kMpl01"
prepareParametricShape.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "kMpl02"
#Heavy Higgs
prepareParametricShape.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "0p014"
prepareParametricShape.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "1p4"
prepareParametricShape.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "5p6"
#2018
#RS
prepareParametricShape.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "kMpl001"
prepareParametricShape.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "kMpl01"
prepareParametricShape.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "kMpl02"
#Heavy higgs
prepareParametricShape.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "0p014"
prepareParametricShape.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "1p4"
prepareParametricShape.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "5p6"

#Or run all of them
#no 2016 samples at the moment of writing
for i in {2017,2018}; do echo $i; for coup in {"kMpl001","kMpl01","kMpl02","0p014","1p4","5p6"}; do prepareParametricShape.exe $i "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/${i}/workspaces" "${mainpath}/output/${i}/FinalParametricShape/workspaces" ${coup}; done; done;

To view all plots easily put them in eos www. 
for i in {2017,2018}; do echo $i; 
cp -r ${mainpath}/output/$i/FinalParametricShape/plots/*.png /eos/user/a/apsallid/www/exodiphotons/$i/FinalParametricShape;
done;


```
</p>
</details>

## Fifth step : Test the final shape against the reconstructed one 

We should test the final parametric signal shape against the reconstructed one. The code for this task is testShapes.cc . The input reconstructed dataset and the final parametric shape that was previously 
created are plotted one on top of the other. In this way, data and final shape can be inspected.

In order of the code to run it needs the year, the path to the input sample trees, the path to the input workspaces that contain the reconstructed dataset, the path where the workspaces with the parametric signal model is and the coupling. It will produce, apart from the comparison plot of the two shapes, a txt file with info on the goodness of the fit. 

<details><summary>Recipe for fifth step</summary>
<p>

```

#make some structure
for i in {2016,2017,2018}; do echo $i; 
mkdir -p output/${i}/FinalParametricShape/comparison; 
mkdir -p /eos/user/a/apsallid/www/exodiphotons/$i/FinalParametricShape/comparison;
cp /eos/user/a/apsallid/www/exodiphotons/index.php /eos/user/a/apsallid/www/exodiphotons/$i/FinalParametricShape/comparison/.;
done;

export mainpath="/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis"

#2017
testShapes.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "kMpl001"
testShapes.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "kMpl01"
testShapes.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "kMpl02"
testShapes.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "0p014"
testShapes.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "1p4"
testShapes.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2017/workspaces" "${mainpath}/output/2017/FinalParametricShape/workspaces" "5p6"

#2018
testShapes.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "kMpl001"
testShapes.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "kMpl01"
testShapes.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "kMpl02"
testShapes.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "0p014"
testShapes.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "1p4"
testShapes.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/input/2018/workspaces" "${mainpath}/output/2018/FinalParametricShape/workspaces" "5p6"

#Save in webpage for quick inspection
for i in {2017,2018}; do echo $i; 
cp ${mainpath}/output/$i/FinalParametricShape/comparison/*.png /eos/user/a/apsallid/www/exodiphotons/$i/FinalParametricShape/comparison/.;
done;


```
</p>
</details>

## Sixth step : Calculate parametric signal nuisances

This code creates plots with the amount of smearing in the signal model, so that we can better see what 
is going to be in the param line of the datacard. It takes as input the year, the path to the input sample trees, the path where the workspaces with the parametric signal model is, the path where the output plots will be placed and the coupling.

<details><summary>Recipe for sixth step</summary>
<p>

```
#make some structure
for i in {2016,2017,2018}; do echo $i; 
mkdir -p output/${i}/FinalParametricShape/systematics; 
mkdir -p /eos/user/a/apsallid/www/exodiphotons/$i/FinalParametricShape/systematics;
cp /eos/user/a/apsallid/www/exodiphotons/index.php /eos/user/a/apsallid/www/exodiphotons/$i/FinalParametricShape/systematics/.;
done;

export mainpath="/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis"

#2017
testSystematics.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/FinalParametricShape/workspaces" "${mainpath}/output/2017/FinalParametricShape/systematics" "kMpl001"
testSystematics.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/FinalParametricShape/workspaces" "${mainpath}/output/2017/FinalParametricShape/systematics" "kMpl01"
testSystematics.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/FinalParametricShape/workspaces" "${mainpath}/output/2017/FinalParametricShape/systematics" "kMpl02"
testSystematics.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/FinalParametricShape/workspaces" "${mainpath}/output/2017/FinalParametricShape/systematics" "0p014"
testSystematics.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/FinalParametricShape/workspaces" "${mainpath}/output/2017/FinalParametricShape/systematics" "1p4"
testSystematics.exe 2017 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2017/FinalParametricShape/workspaces" "${mainpath}/output/2017/FinalParametricShape/systematics" "5p6"
#2018
testSystematics.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/FinalParametricShape/workspaces" "${mainpath}/output/2018/FinalParametricShape/systematics" "kMpl001"
testSystematics.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/FinalParametricShape/workspaces" "${mainpath}/output/2018/FinalParametricShape/systematics" "kMpl01"
testSystematics.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/FinalParametricShape/workspaces" "${mainpath}/output/2018/FinalParametricShape/systematics" "kMpl02"
testSystematics.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/FinalParametricShape/workspaces" "${mainpath}/output/2018/FinalParametricShape/systematics" "0p014"
testSystematics.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/FinalParametricShape/workspaces" "${mainpath}/output/2018/FinalParametricShape/systematics" "1p4"
testSystematics.exe 2018 "${mainpath}/Tools/bin/input/trees" "${mainpath}/output/2018/FinalParametricShape/workspaces" "${mainpath}/output/2018/FinalParametricShape/systematics" "5p6"

#Save in webpage for quick inspection
for i in {2017,2018}; do echo $i; 
cp ${mainpath}/output/$i/FinalParametricShape/systematics/*.png /eos/user/a/apsallid/www/exodiphotons/$i/FinalParametricShape/systematics/.;
done;

```
</p>
</details>





