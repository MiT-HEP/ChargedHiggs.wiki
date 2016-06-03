# Event

Once the Ntuples are loaded the event is fully stored in the **event** class.
Each Object (Jet, Lepton, ...) is saved in ad hoc sub classes, that will allow to evaluate it in the presence of cuts, systematic shifts, corrections ... Eventually excluding (validating) overlapping objects with respect to some conditions.

A particular class of the event is the `[Weight](https://github.com/MiT-HEP/ChargedHiggs/wiki/Development-Weight)` that stores all the information of weighting the Event.

The Other classes are:
* Jet
* Tau
* Met
* Lepton
