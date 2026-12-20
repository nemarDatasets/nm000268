[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000268-blue)](https://doi.org/10.82901/nemar.nm000268)

Shin2017B
=========

Mental Arithmetic Dataset from Shin et al 2017.

Dataset Overview
----------------
  Code: Shin2017B
  Paradigm: imagery
  DOI: 10.1109/TNSRE.2016.2628057
  Subjects: 29
  Sessions per subject: 6
  Events: left_hand=1, right_hand=2, subtraction=3, rest=4
  Trial interval: [0, 10] s
  Session IDs: 1arithmetic, 3arithmetic, 5arithmetic
  File format: MATLAB
  Data preprocessed: True

Acquisition
-----------
  Sampling rate: 200.0 Hz
  Number of channels: 30
  Channel types: eeg=30, eog=2
  Channel names: AFF1h, AFF2h, AFF5h, AFF6h, AFp1, AFp2, CCP3h, CCP4h, CCP5h, CCP6h, Cz, F3, F4, F7, F8, FCC3h, FCC4h, FCC5h, FCC6h, HEOG, P3, P4, P7, P8, POO1, POO2, PPO1h, PPO2h, Pz, T7, T8, VEOG
  Montage: 10-5
  Hardware: BrainAmp
  Software: MATLAB R2013b
  Reference: linked mastoids
  Ground: Fz
  Sensor type: active electrodes
  Line frequency: 50.0 Hz
  Cap manufacturer: EASYCAP GmbH
  Cap model: custom-made stretchy fabric cap
  Auxiliary channels: EOG (4 ch, horizontal, vertical), ecg, respiration

fNIRS Acquisition
-----------------
  Added by code/shin2017_fnirs_to_bids.py from the upstream NIRS archive (http://doc.ml.tu-berlin.de/hBCI/NIRS/NIRS_01-29.zip).
  Device: NIRScout (NIRx GmbH, Berlin, Germany), continuous wave, wavelengths 760 and 850 nm
  Optodes: 14 sources and 16 detectors on the EEG cap (frontal, motor and visual areas), 36 source-detector channels (72 time series), nominal inter-optode distance 30 mm
  Sampling rate: 10.0 Hz as distributed (the paper reports acquisition at 12.5 Hz)
  Data: raw light intensities in volts, not processed, one SNIRF file per session in sub-*/ses-*/nirs/
  Optode positions: nominal 10-10 cap positions from the BBCI montage file, scaled to a 0.095 m head radius; not digitised
  Events: same trial order, trial_type and value as the EEG events of the same session. The fNIRS recording starts about 44 to 58 s before the EEG recording, so onsets are on the fNIRS clock; align the two recordings on their first event.
  Source files: sourcedata/NIRS/subject NN/{cnt,mrk,mnt}.mat

Participants
------------
  Number of subjects: 29
  Health status: healthy
  Age: mean=28.5, std=3.7
  Gender distribution: male=14, female=15
  Handedness: {'right': 29, 'left': 1}
  BCI experience: naive to MI experiment
  Species: human

Experimental Protocol
---------------------
  Paradigm: imagery
  Number of classes: 2
  Class labels: subtraction, rest
  Trial duration: 10.0 s
  Trials per class: subtraction=30, rest=30
  Study design: Dataset B: mental arithmetic (serial subtraction of one-digit number) versus baseline/rest task
  Feedback type: none
  Stimulus type: visual instruction (subtraction problem and fixation cross)
  Stimulus modalities: visual, auditory
  Primary modality: visual
  Synchronicity: cued-synchronous
  Mode: offline
  Training/test split: False
  Instructions: For the MA task, subjects memorized an initial subtraction (three-digit minus one-digit) displayed for 2s, then repeatedly subtracted the one-digit number from each result. For baseline, subjects rested with no specific thought.

HED Event Annotations
---------------------
  Schema: HED 8.4.0 | Browse: https://www.hedtags.org/hed-schema-browser

  left_hand
    ├─ Sensory-event, Experimental-stimulus, Visual-presentation
    └─ Agent-action
       └─ Imagine
          ├─ Move
          └─ Left, Hand

  right_hand
    ├─ Sensory-event, Experimental-stimulus, Visual-presentation
    └─ Agent-action
       └─ Imagine
          ├─ Move
          └─ Right, Hand

  subtraction
    ├─ Sensory-event, Experimental-stimulus, Visual-presentation
    └─ Agent-action
       └─ Imagine
          ├─ Think
          └─ Label/subtraction

  rest
    ├─ Sensory-event
    ├─ Experimental-stimulus
    ├─ Visual-presentation
    └─ Rest

Paradigm-Specific Parameters
----------------------------
  Detected paradigm: motor_imagery
  Number of repetitions: 20

Data Structure
--------------
  Trials: {'per_session': 20, 'per_condition_session': 10, 'per_condition_total': 30}
  Trials context: Each session: 1 min pre-experiment rest + 20 trials + 1 min post-experiment rest. Trial: 2s visual instruction + 10s task + 15-17s random rest

Preprocessing
-------------
  Data state: preprocessed
  Preprocessing applied: True
  Steps: common average reference, bandpass filtering (0.5-50 Hz), ICA-based EOG rejection, downsampling to 200 Hz
  Highpass filter: 0.5 Hz
  Lowpass filter: 50.0 Hz
  Bandpass filter: [0.5, 50.0]
  Filter type: Chebyshev type II
  Filter order: 4
  Artifact methods: EOG correction, ICA
  Re-reference: car
  Downsampled to: 200.0 Hz

Signal Processing
-----------------
  Classifiers: LDA, Shrinkage LDA
  Feature extraction: CSP, log-variance
  Frequency bands: analyzed=[4.0, 35.0] Hz
  Spatial filters: CSP

Cross-Validation
----------------
  Method: 10x5-fold
  Folds: 5
  Evaluation type: within_subject

Performance (Original Study)
----------------------------
  Ma Eeg Max Accuracy: 75.9
  Ma Hbr Max Accuracy: 80.7
  Ma Hbo Max Accuracy: 83.6

BCI Application
---------------
  Applications: hybrid_bci_research
  Environment: laboratory
  Online feedback: False

Tags
----
  Pathology: Healthy
  Modality: Cognitive
  Type: Cognitive

Documentation
-------------
  Description: Open access dataset for hybrid brain-computer interfaces using EEG and NIRS with motor imagery and mental arithmetic tasks
  DOI: 10.1109/TNSRE.2016.2628057
  License: GPL-3.0
  Investigators: Jaeyoung Shin, Alexander von Lühmann, Benjamin Blankertz, Do-Won Kim, Jichai Jeong, Han-Jeong Hwang, Klaus-Robert Müller
  Senior author: Klaus-Robert Müller
  Contact: h2j@kumoh.ac.kr; klaus-robert.mueller@tuberlin.de
  Institution: Berlin Institute of Technology
  Department: Department of Computer Science, Machine Learning Group
  Address: 10587 Berlin, Germany
  Country: DE
  Repository: GitHub
  Data URL: http://doc.ml.tu-berlin.de/hBCI
  Publication year: 2017
  Funding: Basic Science Research Program through the National Research Foundation of Korea (NRF) funded by the Ministry of Education (NRF-2014R1A6A3A03057524); Ministry of Science, ICT & Future Planning (NRF-2015R1C1A1A02037032); Brain Korea 21 PLUS Program through the NRF funded by the Ministry of Education; Korea University Grant; BMBF (#01GQ0850, Bernstein Focus: Neurotechnology)
  Ethics approval: Ethics Committee of the Institute of Psychology and Ergonomics, Technical University of Berlin (approval number: SH_01_20150330)
  Keywords: Brain-computer interface, BCI, electroencephalography, EEG, hybrid BCI, mental arithmetic, motor imagery, near-infrared spectroscopy, NIRS, open access dataset

Abstract
--------
Open access dataset for hybrid brain-computer interfaces using EEG and NIRS. Includes two experiments: (1) left vs right hand motor imagery, (2) mental arithmetic vs resting state. Dataset validated using baseline signal analysis showing hybrid approach enhances discrimination of mental states. Also includes motion artifacts and physiological data for wide range of validation approaches.

Methodology
-----------
Thirty subjects performed 6 sessions alternating between motor imagery (dataset A: left/right hand) and mental arithmetic (dataset B: MA vs rest). Each session: 20 trials with 2s cue, 10s task, 15-17s rest. EEG recorded at 1000 Hz with 30 channels, downsampled to 200 Hz. Preprocessing: CAR, 0.5-50 Hz bandpass (4th order Chebyshev II), ICA-based EOG rejection. Feature extraction: CSP with log-variance of first/last 3 components using 3s moving window (1s step). Classification: shrinkage LDA with 10x5-fold CV. Hybrid analysis combines EEG and NIRS outputs using meta-classifier.

NEMAR Submission Notes
----------------------
  Files: 29 subjects with 6 sessions each. Every session folder holds one EEG recording (eeg/*.bdf) and one fNIRS recording (nirs/*.snirf), 174 of each in the dataset. Both files are listed in the scans.tsv of the session.
  Raw and processed: the EEG is the MOABB export of the upstream files at 200 Hz (see "Data preprocessed" above). The fNIRS is the light intensity of the upstream files, not processed (see "fNIRS Acquisition").
  Dates: acq_time in scans.tsv and the measurement date of the SNIRF files are the placeholder 2017-01-01T00:00:00, the same for every recording. It is not the day of recording.
  Participants: participants.tsv has 29 rows and gives no handedness per participant. The "Handedness" line above (29 right, 1 left) and the "Methodology" text come from the dataset metadata of MOABB and add up to 30, one more than the 29 participants of the dataset; this was not corrected here.
  License: GNU General Public License, version 3. The full text is in the LICENSE file.

References
----------
Shin, J., von Lühmann, A., Blankertz, B., Kim, D.W., Jeong, J., Hwang, H.J. and Müller, K.R., 2017. Open access dataset for EEG+NIRS single-trial classification. IEEE Transactions on Neural Systems and Rehabilitation Engineering, 25(10), pp.1735-1745.

GNU General Public License, Version 3 `<https://www.gnu.org/licenses/gpl-3.0.txt>`_
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Hochenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896). https://doi.org/10.21105/joss.01896

Pernet, C. R., Appelhoff, S., Gorgolewski, K. J., Flandin, G., Phillips, C., Delorme, A., Oostenveld, R. (2019). EEG-BIDS, an extension to the brain imaging data structure for electroencephalography. Scientific Data, 6, 103. https://doi.org/10.1038/s41597-019-0104-8

---
Generated by MOABB 1.5.0 (Mother of All BCI Benchmarks)
https://github.com/NeuroTechX/moabb

## Version 1.2.0 (2026-12-20)

Rebuilt BIDS recordings in lossless IEEE-754 float32 BrainVision (`.vhdr`/`.vmrk`/`.eeg`) format using MOABB develop (`11005f45`): Rebuilt all 174 EEG sessions (motor imagery and mental arithmetic) across 29 subjects in lossless float32 BrainVision format while preserving all nirs/ recordings. Existing `sourcedata/` files and `participants.tsv` entries are preserved; prior v1.1.0 `*_scans.tsv` tables are archived under `sourcedata/scans-1.1.0/`.
