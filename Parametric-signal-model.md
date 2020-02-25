The creation of the parametric signal model requires passing through a number of steps. Here 
we will describe each one. 

## First step : Prepare trees

The structure of the output files by the official diphoton-analysis is not the desired one for performing the parametric signal fit with RooFit. RooFit needs a tree-branch structure where the branch must be the variable we want to import. Apart from that, it is helpful to include the GenDiphoton variables in a single tree than to have them in a separate one (tree or file). For this reason, we restructure the input files using the prepareTrees.cc code. 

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





