# Local run
* To run locally, you can call directly the looper with:
```
$python python/Loop.py --help
Usage: Loop.py [options]

Options:
  -h, --help         show this help message and exit
  -v, --verbose      Verbose
  -d DAT, --dat=DAT  Configuration file
```
For example:
```
python python/Loop.py -v -d dat/config.dat
```

Given that it will chain all the entries, it will end up being slow.
Can be useful for debug, on small files (like the input.dat produced by the batch submission) 
to test fixes and changes.