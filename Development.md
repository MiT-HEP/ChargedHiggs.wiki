# Development:
* Looper
   * Loader
   * Event 
       * Weight
       * Jets
       * Leptons
       * Taus
       * Photons
   * Smearings
* Fitter
* Combine

## Looper
The Looper is the core structure behind the analysis of the ntuples.
It calls all the subsidiaries analysis defining the basic operation in the loop:
* Inits and Configure the different components needed to run
* Execute Loop over the entries:
    * for each systematics makes the +1/-1 change, revalidate the objects, and rerun the analysis.

It's `main` is the `python/Loop.py` itself. This takes the config, Parse it (`ParseDat`) and takes the opportune action on the looper class.

## Loader
the interface that reads the ntuples and populate the events is separated from the Looper. 
This will eventually allow to re-use the structure on different ntuples, once a way to read them is provided.

**WARNING** The Loader uses the IsRealData() in `FillEvent` so this is one of the first values that needs to be populated.
The FillEventInfo is stripped out for this scope. The pre-fetching further allow to load the mc weights before the MC is processed.

A Factory is provided for the loader, so it can be constructed from a string.

The call of functions is specified in the `Loop::FillEvents`:
```
	loader_->FillEventInfo();

	if ( tree_ -> GetTreeNumber() != fNumber)
	{
		NewFile();
	}

	loader_->FillEvent();

	// fead the dumper before clearing the collections
	dump_->Fill();

	loader_->Clear();
```

Look at the existing LoadNero to see an actual working configuration.

## Event

Once the Ntuples are loaded the event is fully stored in the event class.
Each Object (Jet, Lepton, ...) is saved in ad hoc classes, that will allow to evaluate it in the presence of cuts, systematic shifts, corrections ... Eventually excluding (validating) overlapping objects with respect to some conditions.

A particular class of the event is the `Weight` that stores all the information of weighting the Event.

### Weight
[TODO]
