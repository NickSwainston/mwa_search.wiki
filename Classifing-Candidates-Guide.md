# Table of contents
1. [Downloading Candidates](#download)
2. [Running the cand_move.py script](#cand_move)
3. [Periodic Candidate Classification](#Pclassification)
4. [Single Pulse Candidate Classification](#SPclassification)
5. [Checking if a candidate is a known pulsar or a harmonic](#known_puslar)

## Downloading Candidates <a name="download"></a>
First, you need access to our supercomputing clusters Orthrus and Prometheus which you should contact Sammy McSweeney (sammy.mcsweeney@gmail.com ), so he can create an account for you.

To find an observation have a look at the following [google doc](https://docs.google.com/spreadsheets/d/17ajLmbDpMoPWq-2oZZ00jPN5i3ifgIRny81SiYTPQ7o/edit?usp=sharing). On the column labelled "Quick pulsar search?" pick and observation with "Candidates require classification/ranking" And change that to "being classified by (your name)".

Then you want to download the observations candidates from Prometheus to your local machine using a command like this:

`rsync -zru prometheus:/data/nswainston/SMART_cand_sorting/<obsid>/positive_detections <obsid>/`



## Running the cand_move.py script <a name="cand_move"></a>
Then once it's downloaded the move into the obsid's positive_detections directory and run this [script](https://github.com/NickSwainston/misc_scripts/blob/master/cand_move.py). The default method can be run like this:

`python cand_move.py`

It can be a bit tricky to install the dependencies, and the cv2 package doesn't seem to work on all laptops so you can instead use a matplotib method using

`python cand_move.py -m matplotlib`

The script should show you the plot, and then you can give it a ranking from 0 to 5, and it will put it into the subdirectory cand_grade_x where x is your ranking (if you misclick you can manually move the files to a different directory)
The ranking should be as follows:

**5** An excellent candidate that is definitely worth following up

**4** Likely a known pulsar or harmonic of a known pulsar

**3** A possible candidate

**2** A very weak candidate that I have to squint to convince myself that it exists

**1** Noise

**0** RFI (Radio Frequency Interference)

All candidates that are ranked 3 or 5 will be followed up with the full-length observation (80 minutes instead of 10 minutes of data) so feel free to be generous with the 3 rankings if you're unsure.

## Peroidic Candidate Classification <a name="Pclassification"></a>
Here is a breakdown of PRESTO's periodic candidate classification plot using a bright detection of my favourite pulsar

![bright detection](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/1255444104_00:36:14.00_-10:33:59.71_900.00ms_Cand.pfd.png)

**Pulse profile:** This is shown in the top left with the label "2 Pulses of Best Profile" (the pulse profile repeated twice). Here you look for a pulsar like signal. The most common is a nice delta function that is greater than the noise. Scattered pulsars (more common at DMs over ~120) show an exponential decay tail due to multi-path scattering. Millisecond pulsars (MSPs) have periods less than ~50 ms and often have much broader (up to 50% of the pulse profile) and complicated pulse profile structure.

**Time plot:** This is shown in the bottom left with a y-axis "Time (s)" and x-axis "Phase". This is where we check if the pulsar is seen throughout the observation, as shown by the dark line through the middle of the example. Pulsars may not be seen in the entire observation due to the following reasons. It can either get fainter at the end of the observation or start faint and get brighter. This is because the tile beam of the MWA does a drift scan meaning that it points at a position on the sky and doesn't correct for the rotation of the earth so parts of the sky can move in and out of the beam. There are intermittent pulsars that sometimes turn "on" and "off" so if you see several bright spots on the time plot, you may be seeing such a pulsar. Be wary of Radio Frequency Interference (RFI) as this is often very limited in time, you will likely see it once in the observation, and it will last less than ~20 s.

**Chi-squared plot:** This is to the right of the time plot with a y-axis "Fraction of Observation" and x-axis "Reduced $\chi^2$". This plot is useful to check if a very faint pulsar is continuously contributing to the pulse profile when it may be too faint to see the signal in the individual time bins of the time plot. If you don't see a continuous rise, it is more likely to be random noise fluctuations contributing to the pulse profile.

**Frequency plot:** This is in the centre middle with y-axis "Sub-band" and "Frequency (MHz)" and x-axis "Phase". This plot is useful to check if the pulsar in continuous in frequency as RFI is often confined to a single frequency (a bandwidth less than 1 MHz). If a pulsar is scintillating strongly, you may see brighter and weaker spots along frequency, but this is fine. If a pulsar is in the side-lobe of the tied-array beam, then you may see it only in a small part of the frequency band (~5 MHz), this is because the beam response and therefore the side-lobes are frequency dependant. Hence, at some frequencies, there is enough sensitivity to detect the pulsar but not at other frequencies.

**Dispersion Measure (DM) plot:** This is in the bottom centre with a y-axis "Reduced $\chi^2$" and x-axis "DM (pc/cm$^3$)". This plot lets us check for DM structure and how confident we are in PRESTO's DM estimate. PRESTO always searches a range of DMs as we expect roughly Gaussian curve, as shown in the example, to confirm it is a pulsar. This is because as we get further away from the pulsar's true DM, we won't be correctly accounting for the DM so the pulse profile will get wider which will cause signal-to-noise or Reduced $\chi^2$ to get lower the further we get from the true DM. If we do not see this structure, it is more likely that the signal we observe is just a random noise fluctuation. If the DM peaks at zero that means the signal is terrestrial and therefore RFI.

**Period plot:** This is the middle right plot with a y-axis "Reduced $\chi^2$" and x-axis "Period - <period> (ms)". This plot, similar to the DM plot, lets us check for period structure and how confident we are in PRESTO's period estimate. As before we look for a roughly gaussian structure as when we move away from the true period the pulses aren't stacked accurately, creating a wider pulse profile which will cause signal-to-noise or Reduced $\chi^2$ to get lower the further we get from the true period.

**P-dot plot:** This is the top right plot with a y-axis "Reduced $\chi^2$" and x-axis "P-dot - <P-dot> (ms)". This is the same as the period plot, but it is for the period derivative so only really useful for binary pulsar searches (which we don't currently do by default).

**Period vs P-dot plot:** This is the bottom right plot with a y-axis "P-dot - <P-dot> (ms)" and x-axis "Period - <period> (ms)". This is probably the less useful plot as it is only useful for checking that there isn't a second equally high peak in P/P-dot space and that your detection isn't a random fluctuation.

**Data values:** This is all the text in the top right. The most useful values are "P$_{bary}$ (ms)" (check that this value isn't a factor of 1 s as RFI often is), "Dispersion Measure (DM: pc/cm$^3$)" (check this isn't 0) and the position "RA$_{J200}$" and "DEC$_{J200}$". All of which is useful when checking if you candidate is a known pulsar (see section [Checking if a candidate is a known pulsar or a harmonic](#known_puslar))


## Single Pulse Candidate Classification <a name="SPclassification"></a>
In progress


## Checking if a candidate is a known pulsar or a harmonic <a name="known_puslar"></a>
To check if a candidate is a known pulsar got to the [ATNF Pulsar Database](https://www.atnf.csiro.au/research/pulsar/psrcat/)

Check the Jname, DM and P0 boxes.

### Checking for known pulsars with the same P and DM

Below is an example of a candidate.

![atnf_check_eg1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/atnf_check_eg1.png)

Scroll down to the "Condition" window and input

`(DM > low_dm && DM < high_dm) && (P0 > low_period_in_seconds && P0 < high_period_in_seconds)`

For this candidate, there is no clear DM or period peak, so we use the whole range (it is always best to over search rather than under search)

`(DM > 73 && DM < 73.5) && (P0 > 0.166 && P0 < 0.167)`

Then scroll down and click TABLE and you will get the following output

![atnf_check_eg1_out](https://github.com/NickSwainston/mwa_search/blob/master//wiki_images/atnf_check_eg1_out.png)

Since J0742-2822 is within 30 degrees of the candidate position and the pulsars is only visable in part of the frequency plot it is clear that this is a side-lobe detection of a known pulsar and should be given a **rank of 4**.

### Checking for harmonics of known pulsars

Below is an example of a candidate that returned no results from the above check.

![atnf_check_eg2](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/atnf_check_eg2.png)

There are 7 peaks in the pulse profile (or 14 if you count the repeated profile) so this is harmonic candidate. Searching for harmonics is tricky because they're not always integer factors of the true period. It's best to first find one with a similar DM and roughly similar position and then divide the candidate period with the known pulsar period and see if it's a reasonable fraction. To do this we use the condition table for only DM so for candidate we input

`(DM > 40 && DM < 45)`

I chose these DM values because the peak in DM is between these values. Then use the "Within circular boundary" options to search 30 degrees around the RAJ and DECJ position like so:

![atnf_check_eg2_in](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/atnf_check_eg2_in.png)

Which after clicking TABLE you get the output:

![atnf_check_eg2_out](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/atnf_check_eg2_out.png)

So since our profile has 7 peaks, our period is likely 1.733495 / 7 = 0.247642. If we divide the periods of J0820-1350 by this period we get 1.238130 / 0.247642 = 4.999677 so since that's so close to an interger we can safely say that we detected the 5/7th harmoic of J0820-1350 and give this candidate a **rank of 4**



