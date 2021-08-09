# Table of contents
1. [Setting up a connection to the MWA Pulsar Database server](#connection)
2. [Connecting to the MWA Pulsar Database](#connect)
3. [Ranking candidates on the MWA Pulsar Database](#db_ranking)
4. [Periodic Candidate Classification](#Pclassification)
5. [Single Pulse Candidate Classification](#SPclassification)
6. [Checking if a candidate is a known pulsar or a harmonic](#known_puslar)
    1. [Checking for known pulsars with the same P and DM](#known_puslar_P_DM)
    2. [Checking for harmonics of known pulsars](#known_puslar_harm)
    3. [Final checks for known puslars](#final_check)
7. [Rank 4 and 5 example candidates](#r45)
    1. [Faint example 1](#r45_f1)
    2. [Sidelobe example 1](#r45_sl1)
    3. [Sidelobe example 2](#r45_sl2)
    4. [Sidelobe example 3](#r45_sl3)
    5. [Harmonic example 1](#r45_h1)
    6. [Harmonic example 2](#r45_h2)
    7. [Harmonic example 3](#r45_h3)
8. [Rank 3 example candidates](#r3)
    1. [Faint example 1](#r3_f1)
    2. [Faint example 2](#r3_f2)
    3. [Single Pulse example 1](#r3_sp1)
    4. [Single Pulse example 2](#r3_sp2)
    5. [Millisecond Pulsar (MSP) example 1](#r3_msp1)
    6. [Harmoic side-lobe example 1](#r3_hsl1)
    7. [Harmoic side-lobe example 2](#r3_hsl2)
9. [Rank 2 example candidates](#r2)
    1. [Faint example 1](#r2_f1)
10. [Rank 1 example candidates](#r1)
11. [Rank 0 example candidates](#r0)
    1. [RFI example 1](#r0_1)
    2. [RFI example 2](#r0_2)
    3. [RFI example 3](#r0_3)
    4. [RFI example 4](#r0_4)
12. [(Deprecated) Downloading Candidates](#download)
13. [(Deprecated) Running the cand_move.py script](#cand_move)

## Setting up a connection to the MWA Pulsar Database server <a name="connection"></a>
The MWA Pulsar Database is not currently hosted on a website that is hosted on a Nimbus server at Pawsey. To get access to the server, you need a private key that was shared on the pulsar slack group. If you don't have access to slack, contact me, and I'll send it to you. Move the key to ~/.ssh and change the permissions using.

`chmod go-rwx ~/.ssh/smart-web-app`

Now that your ssh key is setup up so you do not have to repeat these steps again

## Connecting to the MWA Pulsar Database  <a name="connect"></a>
Whenever you want to access the database and its webpage, you can forward a port to the server with the following command.

`ssh -L 8000:localhost:8000 -i ~/.ssh/smart-web-app ubuntu@146.118.70.124`

Leave the terminal open and in a web browser, go to the page `http://localhost:8000/`, and you should have access to the database. To rank the candidates, you need an account which you can request from me (Nick). Once you have one, if you're not logging in you'll see something like this:

![not_logged_in_yet](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/not_logged_in_yet.png)

If you see this, click the login in link and input your username and password. If this is your first time, remember to change your password first. Once you're logged in, you should see something like this:

![already_logged_in](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/already_logged_in.png)

If so you're ready to move onto the next step.

## Ranking candidates on the MWA Pulsar Database <a name="db_ranking"></a>
To rank the candidates, go to the candidate ranking page using the url `http://localhost:8000/candidates_ratings/` or clicking the "Candiate Rating" link on the homepage. This will bring you to a screen like this:

![not_rated](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/not_rated.png)

Click on any of the images (doesn't matter if you've already ranked them) and it should take you to the candidate ranking app:

![example_rating](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/example_rating.png)

Tick the "Is RFI?" box if you think it is RFI and any notes (explained soon) then click the 1 to 5 in buttons to give it a ranking from 1 to 5.

The ranking should be as follows:

**5** An bright, excellent candidate that is definitely worth following up

**4** Likely a pulsar but not extremely bright

**3** A weak possible candidate

**2** A very weak candidate that I have to squint to convince myself that it exists

**1** Noise

**RFI** RFI (Radio Frequency Interference). You mark RFI by ticking (clicking) the RFI box and then giving the candidate a ranking. If you think there is a pulsar and RFI you can click RFI and give it a high ranking.

All candidates with an average ranking of 3 or more will be followed up with the full-length observation (80 minutes instead of 10 minutes of data), so feel free to be generous with the 3 rankings if you're unsure.

### Notes
The "Notes (is it a known pulsar?)" window is a field that all users can edit to label candidates in any way the user sees fit. This is designed so we can use SQL queries to find all candidates with similar notes, for example, all the candidates with the same pulsar name. The following are some standard notes to label the candidates with:

**KP <Jname>** This label is for known pulsars and their Jnames. For example, [this candidate](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/example_rating.png) should be labelled "KP J2330-2005".

**GL** This label is for pulsars in the grating lobes (also known as side lobes). For example, [this candidate](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/example_rating.png) can only be seen in part of the frequency band so this is likely a grating lobe detection so should be labelled "GL"

**Harm <factor>** This label is for harmonics of known pulsars. For example, [this candidate](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r45_scattered_or_harmonic.png) is a 13/2 harmonic of J0820-1350 (will be explained in future sections) so should be labelled "Harm 6.5"

## Periodic Candidate Classification <a name="Pclassification"></a>
Here is a breakdown of PRESTO's periodic candidate classification plot using a bright detection of my favourite pulsar

![bright detection](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/1255444104_00:36:14.00_-10:33:59.71_900.00ms_Cand.pfd.png)

**Pulse profile:** This is shown in the top left with the label "2 Pulses of Best Profile" (the pulse profile repeated twice). Here you look for a pulsar like signal. The most common is a nice delta function that is greater than the noise. Scattered pulsars (more common at DMs over ~120) show an exponential decay tail due to multi-path scattering. Millisecond pulsars (MSPs) have periods less than ~50 ms and often have much broader (up to 50% of the pulse profile) and complicated pulse profile structure.

**Time plot:** This is shown in the bottom left with a y-axis "Time (s)" and x-axis "Phase". We check if the pulsar is seen throughout the observation, as shown by the dark line through the middle of the example. Pulsars may not be seen in the entire observation due to the following reasons. It can either get fainter at the end of the observation or start faint and get brighter. This is because the tile beam of the MWA does a drift scan meaning that it points at a position on the sky and doesn't correct for the rotation of the earth so parts of the sky can move in and out of the beam. There are intermittent pulsars that sometimes turn "on" and "off", so if you see several bright spots on the time plot, you may be seeing such a pulsar. Be wary of Radio Frequency Interference (RFI) as this is often very limited in time, you will likely see it once in the observation, and it will last less than ~20 s.

**Chi-squared plot:** This is to the right of the time plot with a y-axis "Fraction of Observation" and x-axis "Reduced $\chi^2$". This plot is useful to check if a very faint pulsar is continuously contributing to the pulse profile when it may be too faint to see the signal in the individual time bins of the time plot. If you don't see a continuous rise, it is more likely to be random noise fluctuations contributing to the pulse profile.

**Frequency plot:** This is in the centre middle with y-axis "Sub-band" and "Frequency (MHz)" and x-axis "Phase". This plot is useful to check if the pulsar is continuous in frequency as RFI is often confined to a single frequency (a bandwidth less than 1 MHz). If a pulsar is scintillating strongly, you may see brighter and weaker spots along frequency, but this is fine. If a pulsar is in the side-lobe of the tied-array beam, then you may see it only in a small part of the frequency band (~5 MHz). This is because the beam response and, therefore, the side-lobes are frequency dependant. Hence, at some frequencies, there is enough sensitivity to detect the pulsar at some frequencies but not at other frequencies.

**Dispersion Measure (DM) plot:** This is in the bottom centre with a y-axis "Reduced $\chi^2$" and x-axis "DM (pc/cm$^3$)". This plot lets us check for DM structure and how confident we are in PRESTO's DM estimate. PRESTO always searches a range of DMs as we expect roughly Gaussian curve, as shown in the example, to confirm it is a pulsar. This is because as we get further away from the pulsar's true DM, we won't be correctly accounting for the DM, so the pulse profile will get wider, which will cause signal-to-noise or Reduced $\chi^2$ to get lower the further we get from the true DM. If we do not see this structure, it is more likely that the signal we observe is just a random noise fluctuation. If the DM peaks at zero, that means the signal is terrestrial and therefore is RFI.

**Period plot:** This is the middle right plot with a y-axis "Reduced $\chi^2$" and x-axis "Period - <period> (ms)". This plot, similar to the DM plot, lets us check for period structure and how confident we are in PRESTO's period estimate. As before, we look for a roughly gaussian structure as when we move away from the true period, the pulses aren't stacked accurately, creating a wider pulse profile which will cause signal-to-noise or Reduced $\chi^2$ to get lower the further we get from the true period.

**P-dot plot:** This is the top right plot with a y-axis "Reduced $\chi^2$" and x-axis "P-dot - <P-dot> (ms)". This is the same as the period plot, but it is for the period derivative, so only really useful for binary pulsar searches (which we don't currently do by default).

**Period vs P-dot plot:** This is the bottom right plot with a y-axis "P-dot - <P-dot> (ms)" and x-axis "Period - <period> (ms)". This is probably the less useful plot as it is only useful for checking that there isn't a second equally high peak in P/P-dot space and that your detection isn't a random fluctuation.

**Data values:** This is all the text in the top right. The most useful values are "P$_{bary}$ (ms)" (check that this value isn't a factor of 1 s as RFI often is), "Dispersion Measure (DM: pc/cm$^3$)" (check this isn't 0) and the position "RA$_{J200}$" and "DEC$_{J200}$". All of which is useful when checking if your candidate is a known pulsar (see section [Checking if a candidate is a known pulsar or a harmonic](#known_puslar))


## Single Pulse Candidate Classification <a name="SPclassification"></a>
In progress


## Checking if a candidate is a known pulsar or a harmonic <a name="known_puslar"></a>
To check if a candidate is a known pulsar got to the [ATNF Pulsar Database](https://www.atnf.csiro.au/research/pulsar/psrcat/)

Check the Jname, DM and P0 boxes.

### Checking for known pulsars with the same P and DM <a name="known_puslar_P_DM"></a>

Below is an example of a candidate.

![atnf_check_eg1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/atnf_check_eg1.png)

Scroll down to the "Condition" window and input

`(DM > low_dm && DM < high_dm) && (P0 > low_period_in_seconds && P0 < high_period_in_seconds)`

For this candidate, there is no clear DM or period peak, so we use the whole range (it is always best to over search rather than under search)

`(DM > 73 && DM < 73.5) && (P0 > 0.166 && P0 < 0.167)`

Then scroll down and click TABLE and you will get the following output.

![atnf_check_eg1_out](https://github.com/NickSwainston/mwa_search/blob/master//wiki_images/atnf_check_eg1_out.png)

Since J0742-2822 is within 30 degrees of the candidate position and the pulsars is only visible in part of the frequency plot, it is clear that this is a side-lobe detection of a known pulsar and should be given a **rank of 4**.

### Checking for harmonics of known pulsars <a name="known_puslar_harm"></a>

Below is an example of a candidate that returned no results from the above check.

![atnf_check_eg2](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/atnf_check_eg2.png)

There are 7 peaks in the pulse profile (or 14 if you count the repeated profile), so this is a harmonic candidate. Searching for harmonics is tricky because they're not always integer factors of the true period. It's best to first find one with a similar DM and roughly similar position and then divide the candidate period with the known pulsar period and see if it's a reasonable fraction. To do this, we only use the condition table for DM, so we input

`(DM > 40 && DM < 45)`

I chose these DM values because the peak in DM is between these values. Then use the "Within circular boundary" options to search 30 degrees around the RAJ and DECJ position like so:

![atnf_check_eg2_in](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/atnf_check_eg2_in.png)

Which after clicking TABLE you get the output:

![atnf_check_eg2_out](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/atnf_check_eg2_out.png)

So since our profile has 7 peaks, our period is likely 1.733495 / 7 = 0.247642. If we divide the periods of J0820-1350 by this period, we get 1.238130 / 0.247642 = 4.999677, so since that's so close to an integer, we can safely say that we detected the 5/7th harmonic of J0820-1350 and give this candidate a **rank of 4**.


### Final checks for known pulsars <a name="final_check"></a>

If you still can't find the pulsar, increase the DM search range to +/- 10. This will help include known pulsars with inaccurate DMs (often due to them not being updated in decades). 

The final check searches other telescopes candidate lists using the following website:

http://www.naic.edu/~deneva/tabscr/tabscr.php

If it's not found there, we are likely the first to find it, and it is cause for celebration!

## Rank 4 and 5 example candidates <a name="r45"></a>

### Faint example 1 <a name="r45_f1"></a>

![r45_f1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r45_faint.png)

This candidate can be seen faintly in the pulse profile, time plot and frequency plot. Even though it is faint, being seen in all 3 of those plots is enough to give us enough confidence to give this candidate a rank of 4 or 5 (depending on whether it is a known pulsar).


### Sidelobe example 1 <a name="r45_sl1"></a>

![r45_sl1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r45_sidelobe.png)

This is a very bright detection. The frequency plot shows that the pulsar is not continuous in frequency as this is a side-lobe detection of J0820-1350. If you see a detection this bright, don't get your hopes up as it's likely a known pulsar.

### Sidelobe example 2 <a name="r45_sl2"></a>

![r45_sl1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r45_sidelobe_2.png)

The frequency plot shows that the pulsar is not continuous in frequency as this is likely a side-lobe detection.


### Sidelobe example 3 <a name="r45_sl3"></a>

![r45_sl1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r45_sidelobe_begin.png)

The frequency plot shows that the pulsar is not continuous in frequency as this is likely a side-lobe detection.


### Harmonic example 1 <a name="r45_h1"></a>

![r45_h1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r45_harmonic.png)

You can see two peaks in the pulse profile, time plot and frequency plot. This is because it is the harmonic of J0450-1248.


### Harmonic example 2 <a name="r45_h2"></a>

![r45_h2](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r45_harmonic_2.png)

You can see three peaks in the pulse profile, time plot and frequency plot. This is because it is the harmonic of J0452-1759.


### Harmonic example 3 <a name="r45_h3"></a>

![r45_h3](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r45_scattered_or_harmonic.png)

The pulse profile is rather wide and looks like it could be scattered, but after checking the ANTF database, it's clear that it's the 13/2 harmonic of J0820-1350 (and a side-lobe detection). J0820-1350's period is 807 ms, and it is common for harmonic candidates with periods much shorter than the true period to appear scattered or broad in its pulse profile.


## Rank 3 example candidates <a name="r3"></a>

### Faint example 1 <a name="r3_f1"></a>

![r3_f1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r3_faint.png)

This candidate can be seen faintly in at least parts of the time plot and frequency plot and shows a nice peak in the DM plot. This makes this candidate worthy of a rank of 3.


### Faint example 2 <a name="r3_f2"></a>

![r3_f2](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r3_faint2.png)

This candidate can be seen faintly in the pulse profile, at least parts of the time plot and frequency plot and shows a nice peak in the DM plot. This makes this candidate worthy of a rank of 3.

### Single Pulse example 1 <a name="r3_sp1"></a>

![r3_sp1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r3_singple_pulse.png)

Don't be alarmed by the horizontal white lines in the time plot. These are a PRESTO plotting artifacts caused by the candidate's long period (6.1 s) and the short obs duration (600 s), meaning there aren't enough pulse rotations to fill the entire time range, so PRESTO leaves gaps. The pulse profile and the frequency plot provide good evidence that this is a pulsar. The infrequent, bright pulses in the time plot suggest it's an intermittent pulsar, so it's best to check the single pulse candidate plot with the same pointing. There is some evidence that it's RFI, such as it peaking at 0 DM, but given the other evidence that it's a pulsar, it's still worth following up, so it's given a ranking of 3.


### Single Pulse example 2 <a name="r3_sp2"></a>

![r3_sp2](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r3_singple_pulse2.png)

The infrequent, bright pulses in the time plot suggest it's an intermittent pulsar, so it's best to check the single pulse candidate plot with the same pointing. It may be an RRAT that PRESTO was unable to find its true underlying period. There is some evidence that it's RFI because it peaked at 0 DM, but there is enough evidence that it is a pulsar, so it is still worth following up and is given a ranking of 3.

### Millisecond Pulsar (MSP) example 1 <a name="r3_msp1"></a>

![r3_msp1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r3_msp.png)

MSPs cause the time and frequency plots to be more pixelated and noisier. Detecting and MSP is a greater scientific achievement than finding and normal pulsar, so it's always best to be more lenient than normal pulsars. There is enough pulsar like signals in the pulse profile, time plot and frequency plot to give this candidate a rank of 3.

### Harmoic side-lobe example 1 <a name="r3_hsl1"></a>

![r3_hsl1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r3_begin_harmonic_sidelobe.png)

Two peaks can be seen in the pulse profile, the time plot and part of the frequency plot. This indicates it is likely the harmonic side-lobe detection and should be given a rank of 3.

### Harmoic side-lobe example 2 <a name="r3_hsl2"></a>

![r3_hsl2](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r3_harmonic_sidelobe.png)

Three peaks can be seen in the pulse profile, the start of the time plot and part of the frequency plot. This indicates it is likely the harmonic side-lobe detection that's only seen at the beginning of the observation and should be given a rank of 3.

## Rank 2 example candidates <a name="r2"></a>

### Faint example 1 <a name="r2_f1"></a>

![r2_f1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/r2_faint.png)

If you squint, you may be able to see a faint signal in the pulse profile, time plot and frequency plot. This is too faint to be ranked 3, so it should be ranked 2 .

## Rank 1 example candidates <a name="r1"></a>


## Rank 0 (RFI) example candidates <a name="r0"></a>


### RFI example 1 <a name="r0_1"></a>

![r0_1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/rfi_1.png)

This candidate is likely RFI due to its ~1 s period and the reverse sweeps in the frequency plot, which is likely due to the RFI having a DM of 0 and it being dedispersed.

### RFI example 2 <a name="r0_2"></a>

![r0_1](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/rfi_example_reverse_sweep.png)

Similar to the above, this candidate is likely RFI due to its ~1 s period and the reverse sweeps in the frequency plot, which is likely due to the RFI having a DM of 0 and was dedispersed.

### RFI example 3 <a name="r0_3"></a>

![r0_2](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/rfi_2.png)

This candidate is likely RFI due to only being seen in one part of the time plot and frequency plot.


### RFI example 4 <a name="r0_4"></a>

![r0_3](https://github.com/NickSwainston/mwa_search/blob/master/wiki_images/rfi_3.png)

This candidate is likely RFI due to only being seen in one part of the time plot and frequency plot.




## (Deprecated) Downloading Candidates <a name="download"></a>
First, you need access to our supercomputing clusters Orthrus and Prometheus, which you should contact Sammy McSweeney (sammy.mcsweeney@gmail.com ) to create an account for you.

To find an observation have a look at the following [google doc](https://docs.google.com/spreadsheets/d/17ajLmbDpMoPWq-2oZZ00jPN5i3ifgIRny81SiYTPQ7o/edit?usp=sharing). On the column labelled "Quick pulsar search?" pick and observation with "Candidates require classification/ranking" And change that to "being classified by (your name)".

Then you want to download the observations candidates from Prometheus to your local machine using a command like this:

`rsync -zru prometheus:/data/nswainston/SMART_cand_sorting/<obsid>/positive_detections <obsid>/`



## (Deprecated) Running the cand_move.py script <a name="cand_move"></a>
Then once it's downloaded the move into the obsid's positive_detections directory and run this [script](https://github.com/NickSwainston/misc_scripts/blob/master/cand_move.py). The default method can be run like this:

`python cand_move.py`

It can be a bit tricky to install the dependencies, and the cv2 package doesn't seem to work on all laptops, so you can instead use a matplotib method using:

`python cand_move.py -m matplotlib`

The script should show you the plot, and then you can give it a ranking from 0 to 5, and it will put it into the subdirectory cand_grade_x where x is your ranking (if you misclick, you can manually move the files to a different directory)