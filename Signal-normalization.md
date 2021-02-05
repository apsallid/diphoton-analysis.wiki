The signal normalization is based on efficiency times acceptance. The main idea is that at the end the final pdf will be a second order polynomial of the mass (MX), while the coefficients of this polynomial will be again a second order polynomial of the coupling (kpl).

The definition is: `Efficiency x acceptance (mX) = Eff(mX) x accept(mX,kpl)`

where 
- `Eff(mX) = < Eff X accept(kpl,mX) / accept(kpl, mX)>`
- `accept: gen-level selection`
- `Eff X accept: reco-level selection`
- `accept(kpl, mX) = p0(kpl) + p1(kpl) * mX + p2(kpl) * mX^2`

The code that performs this task is signalNorm.cc . There are inline comments, that describe the path to the final root file that will contain the norm pdf function in the usual combine tool convention (same name as signal pdf but with a _norm at the end). In brief: 

### Step 1 : Build the Eff(mX) object 

The average efficiency over all couplings graphs per category are fitted and a RooPolyVar of MH is build with the coefficients of that fit.

### Step 2 : Build the accept(mX,kpl) object

The acceptance graphs per category for each coupling are fitted with a second order polynomial. In each category, there will be 3 values for the parameters of each function (p0,p1,p2) for each coupling. Since we have 3 couplings, we fit the 3 values of p0, the 3 values of p1 and the 3 values of p2 and get the 
`acc_coeffs =(p0(kpl), p1(kpl), p2(kpl))` coefficients. Then, the `accept(mX,kpl)` is a RooPolyVar function of MH with acc_coeffs as coefficients. 

### Step 3 : Create the Eff(mX) x accept(mX,kpl) object

Having the objects from the previous steps we create the RooProduct of the two.

Keep in mind that in the `computefficiency` function the selection is applied. Also, in prepareTrees.cc the 
selection is applied but normalized to 1/fb. Both codes reads in Chris's initial ntuples. Furthermore, in order to accelerate running time, first we create a Json file with efficiency (e), acceptance (A) and efficiency times acceptance (exA) and then we read that Json file and perform the task. 

<details><summary>Signal Normalization recipe</summary>
<p>

```
#make some structure
mkdir -p datacards
for i in {2016,2017,2018}; do echo $i; 
mkdir -p output/${i}/signalNorm; 
mkdir -p /eos/user/a/apsallid/www/exodiphotons/$i/signalNorm;
cp /eos/user/a/apsallid/www/exodiphotons/index.php /eos/user/a/apsallid/www/exodiphotons/$i/signalNorm/.;
done;


export mainpath="/afs/cern.ch/work/a/apsallid/CMS/Hgg/exodiphotons/seconditeration/CMSSW_10_2_13/src/diphoton-analysis"

#With the createJson option the insigname argument is dull and the code will run through all signals.
#2016 (Both RS and heavy higgs)
signalNorm.exe 2016 createJson "${mainpath}/output/2016/FinalParametricShape/workspaces" "${mainpath}/datacards" "${mainpath}/output/2016/signalNorm" "grav"
#2017 (Both RS and heavy higgs)
signalNorm.exe 2017 createJson "${mainpath}/output/2017/FinalParametricShape/workspaces" "${mainpath}/datacards" "${mainpath}/output/2017/signalNorm" "grav"
#2018 (Both RS and heavy higgs)
signalNorm.exe 2018 createJson "${mainpath}/output/2018/FinalParametricShape/workspaces" "${mainpath}/datacards" "${mainpath}/output/2018/signalNorm" "grav"

#2016 RS
signalNorm.exe 2016 readJson "${mainpath}/output/2016/FinalParametricShape/workspaces" "${mainpath}/datacards" "${mainpath}/output/2016/signalNorm" "grav"
#2016 Heavy Higgs
signalNorm.exe 2016 readJson "${mainpath}/output/2016/FinalParametricShape/workspaces" "${mainpath}/datacards" "${mainpath}/output/2016/signalNorm" "heavyhiggs"
#2017 RS
signalNorm.exe 2017 readJson "${mainpath}/output/2017/FinalParametricShape/workspaces" "${mainpath}/datacards" "${mainpath}/output/2017/signalNorm" "grav"
#2017 Heavy Higgs
signalNorm.exe 2017 readJson "${mainpath}/output/2017/FinalParametricShape/workspaces" "${mainpath}/datacards" "${mainpath}/output/2017/signalNorm" "heavyhiggs"
#2018 RS
signalNorm.exe 2018 readJson "${mainpath}/output/2018/FinalParametricShape/workspaces" "${mainpath}/datacards" "${mainpath}/output/2018/signalNorm" "grav"
#2018 Heavy Higgs
signalNorm.exe 2018 readJson "${mainpath}/output/2018/FinalParametricShape/workspaces" "${mainpath}/datacards" "${mainpath}/output/2018/signalNorm" "heavyhiggs"


```
</p>
</details>



