Setup
-----

Set up the area with combine as described [here](https://github.com/MiT-HEP/ChargedHiggs/wiki/Installation).   
Use as CMSSW release CMSSW_7_6_5 (*combine doesn't compile in 80X*, though you may try to merge amarini:HiggsAnalysis-CombinedLimit/cmssw80x but not recommended so far).

Run
---

Submit jobs (for more detail see [here](https://github.com/MiT-HEP/ChargedHiggs/wiki/Batch-Submission) ):
~~~bash
POSTFIX=$(date +_%Y_%m_%d)
python script/submit.py -n 100 -q 8nh -d test/Hmumu${POSTFIX} -i dat/configHmumu.dat
python script/submit.py --status -d test/Hmumu${POSTFIX}
~~~

and when all jobs are done merge the files:
~~~bash
python script/submit.py --hadd --clear -d test/Hmumu${POSTFIX}
~~~

Signal Model
------------
~~~bash
mkdir Hmumu
python python/fitter.py -c Fitter -f test/Hmumu/Hmumu${POSTFIX}/Hmumu${POSTFIX}.root -o Hmumu/SignalModel.root  2>&1 | tee /tmp/$USER/log.txt
~~~

Background Model
----------------
~~~bash
python python/fitter.py -c BackgroundFitter -f test/Hmumu/Hmumu${POSTFIX}/Hmumu${POSTFIX}.root -o Hmumu/BackgroundModel.root  2>&1 | tee /tmp/amarini/log2.txt
~~~

Combination
-----------
Analysis is STILL BLIND: always use "-t -1" and "run=expected" in combine!!
I put a possible datacard in test/cms_datacard_hmumu.txt

Convert it in a combine workspace:
~~~bash
text2workspace.py -o cms_datacard_hmumu.root test/cms_datacard_hmumu.txt
combine -M Asymptotic -m 125.09 -t -1 --run=expected cms_datacard_hmumu.root
~~~

> -- Asymptotic --     
> Expected  2.5%: r < 0.9172    
> Expected 16.0%: r < 1.2272    
> Expected 50.0%: r < 1.6953    
> Expected 84.0%: r < 2.3643    
> Expected 97.5%: r < 3.1383   

**N.B.:** In the future I will import all the combination stuff we need in `python/combine.py`

Plots
-----

for the signal plots in categories I was using:
~~~bash
mkdir Hmumu
python script/makeFinalPlotsHmm.py -i test/Hmumu/Hmumu${POSTFIX}/Hmumu${POSTFIX}.root
~~~

Modifying analysis
------------------

for a description of the analysis flow see [here](https://github.com/MiT-HEP/ChargedHiggs/wiki/Analysis)

* Lepton selection is implemented [here](https://github.com/MiT-HEP/ChargedHiggs/blob/master/src/AnalysisHmumu.cpp#L4)
* Categorization is [here](https://github.com/MiT-HEP/ChargedHiggs/blob/master/src/AnalysisHmumu.cpp#L23)
   * when modified python/fitter needs to be modified accordingly.
* Histogram binning is [here](https://github.com/MiT-HEP/ChargedHiggs/blob/master/src/AnalysisHmumu.cpp#L101). Keep it fine. it's easy to rebin later if needed.

