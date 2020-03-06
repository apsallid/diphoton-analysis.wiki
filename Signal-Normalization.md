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
selection is applied but normalized to 1/fb. Both codes reads in Chris's initial ntuples. 
