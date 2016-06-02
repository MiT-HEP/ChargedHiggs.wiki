#Monte Carlo Database

The Monte Carlo Database contains the list of MCs with the info for the normalization (one per line).
Each line is described as follows:
```
label dir/dir/dir SUMW XSEC [SCALES 0..5] [PDFS 0..99] 
``` 

It is read by:
>python/ParseDat.py ReadMCDB

It is handled by the `Weight` class. Each file is checked if (in order) each dir matches the label. If not found by label, it will try to search all the MC to match the full dir path. If none it will fail. The SCALEs and PDFs are the reweight factor with respect to the baseline selection. (SUMW^s/ SUMW^base)

Can be dumped with the script:
```
$python python/mcDatabase.py --help
Usage: usage

Options:
  -h, --help            show this help message and exit
  -e EOS, --eos=EOS     eos directory to scout, will not read the files in the
                        pSet
  -x XSEC, --xsec=XSEC  Use external cross-section
  -l LABEL, --label=LABEL
                        MC label
  -f FILE, --file=FILE  mc_database file name
  -r, --recursive       do same for each subdir
```

E.g.:
```
python python/mcDatabase.py -r -e /store/user/amarini/Nero/v0.4/
```