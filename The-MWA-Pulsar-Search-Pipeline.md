## Purpose
This is a pipeline designed to search for pulsars using the Murchison Widefield Array (MWA) Voltage Capture System (VCS) data. It automates job submission, beamforming and pulsar searching using the PRESTO software suite.

## Beamforming
The tile beam of the MWA has a field-of-view of ~700 square degrees. To sensitively cover this field-of-view requires 3000-7000 tied-array beams that will be calculated in post-processing. _grid.py_ is used to calculate the sky positions of the tied-array beams. The output file of _grid.py_ is used in _mwa_search_pipeline.py_ to send off the required beamforming using _vcstools_'s _make_beam_. The beamformer paper has recently been accepted and is available on [ArXiV](https://arxiv.org/abs/1905.01826).

The _mwa_search_pipeline.py_ will step through each stage of pulsar searching using PRESTO commands and keeping track of each job's processing time and repeating any jobs that fail and repeat them using _search_database.py_.

## Dedispersion
We dedisperse the tied-array beam using _prepsubbands_  from a DM of 1 to 250 pc cm^-3. The DM steps are calculated with _lfDDplan.py_ (currently it's a bit of an approximation, will need to be made more robust). I would like to use a script that implements FDMT algorithm or coherent dedispersion.

## FFT
Performs a FFT on each DM using _realfft_

## Periodic Search
Searches the FFT for a periodic signal using _accelsearch_. Searches frequencies from 0.033 to 1000 Hz (including harmonics) with 16 harmonics. Currently, it does not perform an acceleration search to save on processing time. All the periodic candidates without DM structure are removed using _ACCEL_sift.py_.

## Folding 
Uses _prepfold_ to fold on all significant candidates.

## Candidates 
All pulsars with a signal to noise over 5 are checked by eye.
