[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.on008895-blue)](https://doi.org/10.82901/nemar.on008895)

An EEG Dataset of Overt and Covert Speech Recorded with Tripolar Concentric Ring Electrodes
============================================================================================

Overview
--------
EEG from 16 adult participants recorded with tripolar concentric ring electrodes (TCRE) while they
named pictures aloud (overt speech) or silently (covert speech). Every TCRE provides two co-located
signals: a tripolar signal (an estimate of the surface Laplacian) and an emulated conventional disc
signal (recorded from the outer ring). The dataset therefore allows a direct comparison of Laplacian
and conventional EEG recorded at the same scalp positions.

Participants
------------
16 adults (sub-01 to sub-16). participants.tsv lists gender, handedness,
language background, TCRE size (4 or 10 mm outer diameter), electrodes per array, EOG channels
and run order. Participants are identified only by their BIDS labels.

Task
----
4 runs of 50 trials per participant (200 trials), one condition per run: 2 overt runs and 2 covert
runs; the run order differs between participants (participants.tsv, run_order).
Each trial: a picture shown for 3.5 s, during which the participant named it aloud (overt) or
silently (covert), followed by a 2.5 s grey screen (rest).
Events: one marker at each picture onset, labelled Stimulus/Overt or Stimulus/Covert
(events.tsv). The grey screen began 3.5 s after each marker; it has no marker of its own.

Recording
---------
BrainAmp amplifier and BrainVision Recorder (Brain Products GmbH). Reference and ground on the right
mastoid. Sampling rate 1000 Hz (sub-01) or 2500 Hz (all others); resolution 0.1 uV.
Hardware filters: high-pass 10 s time constant (0.016 Hz); low-pass 1000 Hz (40/42-channel recordings)
or 250 Hz (56/64-channel recordings). No notch or software filter during recording.
Power-line frequency 60 Hz.

Channels
--------
TCRE k is recorded on channels 2k-1 and 2k:
  odd channel  (2k-1) = tripolar (TCRE Laplacian) signal
  even channel (2k)   = emulated disc signal of the same electrode (channel name ends in "h")
The channel names are placeholder labels from the recording software; they do NOT give the
electrode positions. Positions are given by the array layout below.

The electrodes form four arrays centred on F4, P6, F3 and P5 (10-10 system). Channels are ordered
by array (F4, P6, F3, P5) and, within an array, from the lowest (most inferior) electrode upward.

  Participants                       Electrodes per array   Array channels   EOG channels
                                     (F4/P6/F3/P5)
  sub-01                             5/5/5/5                1-40             none
  sub-07, 08, 09, 14, 15, 16         5/5/5/5                1-40             41-42
  sub-05, 06                         7/7/7/7                1-56             none
  sub-02, 03, 04, 10                 8/8/8/8                1-64             none
  sub-11, 12, 13                     8/7/8/8                1-62             63-64

EOG channels: two standard disc electrodes (not TCREs), placed above and to the right of one eye,
recorded as the last two channels. They are labelled EOG in channels.tsv, so
mne_bids.read_raw_bids loads them as EOG and picks="eeg" excludes them.

Code
----
code/make_cleaned_epochs.py (with code/channel_sets.py) generates derivatives/cleaned-epochs from the
raw data. The analysis code of the data descriptor is available at
https://github.com/parasmemon/tcre-overt-covert-speech-eeg

Derivatives
-----------
derivatives/cleaned-epochs: ready-to-use epochs (MNE .fif) of the array channels only
(EOG channels removed): 60 Hz notch, 1-40 Hz band-pass (zero-phase FIR), epochs -0.5 to 2.5 s
around each picture onset, baseline -0.5 to 0 s, original sampling rate, no rejection.
100 overt and 100 covert epochs per participant. See derivatives/cleaned-epochs/README.

Loading
-------
  from mne_bids import BIDSPath, read_raw_bids
  raw = read_raw_bids(BIDSPath(subject="01", task="OvertCovert", datatype="eeg", root="."))
  import mne
  epochs = mne.read_epochs("derivatives/cleaned-epochs/sub-01/eeg/sub-01_task-OvertCovert_desc-cleaned_epo.fif")

Notes
-----
- Absolute amplitudes differ between tripolar and disc signals; compare them with relative
  (scale-free) measures such as relative band power, percentage change or correlation.
- Each run contains only one condition, so overt/covert comparisons are also comparisons between runs.
- Participants often began naming soon after picture onset; speech-related muscle activity is
  present in overt trials.

References
----------
Memon, P.Q.; Anderson, C.; Memon, Z.Q.; Memon, S.; Qadir, A. Comparative Analysis of Tri-Polar Concentric
Ring and Conventional Electrodes for Overt and Covert Speech. Sensors 2026, 26, 4084.
https://doi.org/10.3390/s26134084

Memon, P.Q.; Anderson, C.W.; Memon, S. Overt and Covert Speech-State Classification from Tripolar
Concentric Ring Electrode EEG: A 4 mm and 10 mm Configuration Study. Sensors 2026, 26, 6587.
https://doi.org/10.3390/s26206587

Appelhoff, S., et al. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and
facilitating their analysis. Journal of Open Source Software 4, 1896. https://doi.org/10.21105/joss.01896

Pernet, C. R., et al. (2019). EEG-BIDS, an extension to the brain imaging data structure for
electroencephalography. Scientific Data 6, 103. https://doi.org/10.1038/s41597-019-0104-8
