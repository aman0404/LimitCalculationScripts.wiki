To plot the Brazilian plot for your limits, please run the combine tool.

**The Combine Tool script generated below files for each mass point**
* higgsCombineTest.AsymptoticLimits.mH**.root, where ** : 250, 500, 750, .... 2500 (for VBF Z')
* In this root file, limit branch has limits at 1sigma, 2sigma ...

In the calculateLimit.py script,
* Mass points can be changed using points array
* signal cross-section values can be changed using xsec array
* To plot the brazilian plot, run :
  * **python calculateLimit.py 0.1**
* 0.1 : coupling parameter for VBF Z' 

