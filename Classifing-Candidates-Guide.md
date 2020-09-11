# Table of contents
1. [Downloading Candidates](#download)
2. [Running the cand_move.py script](#cand_move)
3. [Candidate Classification](#classification)
4. [Checking if a candidate is a known pulsar or a harmonic](#known_puslar)

## Downloading Candidates <a name="download"></a>
First, you need access to our supercomputing clusters Orthrus and Prometheus which you should contact Sammy McSweeney (sammy.mcsweeney@gmail.com ) so he can create an account for you.

To find an observation have a look at the following [google doc](https://docs.google.com/spreadsheets/d/17ajLmbDpMoPWq-2oZZ00jPN5i3ifgIRny81SiYTPQ7o/edit?usp=sharing). On the column labelled Quick pulsar search? pick and observation with "Candidates require classification/ranking" And change that to "being classified by (your name)".

Then you want to download the observations candidates from Prometheus to your local machine using a command like this

`rsync -zru prometheus:/data/nswainston/SMART_cand_sorting/<obsid>/positive_detections <obsid>/`



## Running the cand_move.py script <a name="cand_move"></a>
Then once it's downloaded the move into the obsid's positive_detections directory and run this [script](https://github.com/NickSwainston/misc_scripts/blob/master/cand_move.py). The default method can be run like this

`python cand_move.py`

It can be a bit tricky to install the dependencies and the cv2 package doesn't seem to work on all laptops so you can instead use a matplotib method using

`python cand_move.py -m matplotlib`

The script should show you the plot and then you can give it a ranking from 0 to 5 and it will put it into the subdirectory cand_grade_x where x is your ranking (if you misclick you can manually move the files to a different directory)
The ranking should be as follows

5 an excellent candidate that is definitely worth following up

4 likely a known pulsar or harmonic of a known pulsar

3 a possible candidate

2 A very weak candidate that I have to squint to convince myself that it exists

1 Noise

0 RFI (Radio Frequency Interference)

## Candidate Classification <a name="classification"></a>
In progress


## Checking if a candidate is a known pulsar or a harmonic <a name="known_puslar"></a>
To check if a candidate is a known pulsar got to the [ATNF Pulsar Database](https://www.atnf.csiro.au/research/pulsar/psrcat/)

Check the Jname, RAJ, DECJ, DM and P0 boxes

Scroll down to the "Condition" window and input

`(DM > low_dm && DM < high_dm) && (P0 > low_period && P0 < high_period)`

eg


`(DM > 39.5 && DM < 40.5) && (P0 > 0.54 && P0 < 0.550)`

Then scroll down and click TABLE

Then see if any pulsars come up. They can be up to 30 degrees away as they may be in a sidelobe.

Searching for harmonics is tricky because they're not always integer factors of the true period. It's best to first find one with a similar DM and roughly similar position and then divide the candidate period with the known pulsar period and see if it's a reasonable fraction. For example, I think I found a harmonic that was 5/8ths of the period 