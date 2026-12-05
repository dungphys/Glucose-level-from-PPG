# Signal processing: Photoplethysmogram (PPG) for glucose level

**Author:** Anh Dung Le  
**Date:**
November 2026  
**License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.en)

## **Table of Contents**

1. [Objective](#1-objective)
2. [Data Information](#2-data-information)
3. [Core Processing](#3-core-processing)
4. [Features Extractions](#4-feature-extraction)
5. [Machine Learning Modelling](#5-machine-learning-modelling)


## <font color="Orange">**1. Objective** </font>

This project focuses on the processing of photoplethysmography (PPG) signals acquired from a pulse sensor for the purpose of blood glucose level estimation. The pipeline begins with signal acquisition and preprocessing, which includes filtering, removal of baseline wander, and accurate detection of peaks and other morphological landmarks in the PPG waveform.

Following preprocessing, a set of features is extracted from the cleaned signals. These features serve as inputs to a regression model that maps PPG-derived characteristics to estimated blood glucose concentrations. The author hopes this project can be useful for further research and development in PPG-based glucose monitoring.

## <font color="Orange">**2. Data information**</font>

- **Short description:** The dataset of photoplethysmography signals collected from a pulse sensor to measure blood glucose level
- **Contributors:** Ali Kermani and Hossein Esmaeili
- **DOI**: [10.17632/37pm7jk7jn.4](https://data.mendeley.com/datasets/37pm7jk7jn/4)
- **Published Date:** 10 September 2025
- **Version:** 4
- **Detailed description (copied from the source):** 
    > The presented dataset, which was sampled by the research team of the digital systems of the University of Science and Technology in Mazandaran, Behshahr, Iran, includes 67 raw PPG signals with 2175 Hz sampling frequency along with labeled data: age, gender, and the invasive blood glucose level which can be used in other studies and learning algorithms.

    > A total of 67 PPG signal samples were obtained from 23 individuals. The sampling process was carried out as follows: after completing a questionnaire by the volunteers, the PPG signal was obtained from the first band of the index finger using the pulse sensor. Then, blood glucose levels were measured using the invasive method with the Accu-CheckTM [1] self-monitoring device of the Active series with a calibration kit of 333.the labeling was performed respectively.

    >The pulse sensor used in this study employs a green-colored 550-nm optical transmitter and an APDS9008 photodiode receiver. The received signal is amplified by a low-frequency operational amplifier (MCP6001) and passed through an RC filter to control the amplification of the signal and the noise carried along with it. The carrier signal is then passed through a rectifier diode (inverse leakage current protector) and enters the ADC pin of the Atmega328TM microcontroller. In the process of obtaining the PPG signal from individuals, factors such as avoiding movement were considered to ensure that the obtained signal meets the conditions of a standard PPG signal to use in the studies.

    >This dataset includes 67 samples of PPG signals obtained from the fingertip area of individuals. These signals were sampled from different individuals under appropriate conditions using a pulse sensor consists of APDS-9008 device. 

    >The dataset consists in an archive file named ‘PPG_Dataset.zip’, containing three folders: ‘RawData’, ‘Labels’, and 'Figures' which contain 134 files (67 mat and 67 csv files), 136 files (68 mat and 68 csv files), and 67 JPG files, respectively. The raw data mat files (in RawData folder) contain PPG signals correspond to the 12 bits ADC output of the photodetector lighted with the green LED. It was named as 'signal_XX_XXXX.mat' and 'signal_XX_XXXX.csv' in which XX and XXXX are corresponded to the participant ID and to the number of data acquired from one participant. The total duration of recording session is 674621 milliseconds. The 'Labels' folder contains 'Label_XX_XXXX.mat' and 'Label_XX_XXXX.csv' files named as similar as the raw data file name. Each label contains a table whose first column is the participant ID (1-23), second column is gender(male/female), third column is age (years), forth column is blood glucose level (mg/dLitr), fifth column is height, and sixth column is weight for each participant, totally 23 volunteers. The 'Figures' folder contains the images of signals in JPG format: 'fig_XX_XXXX.jpg'. The naming is the same as the raw data file name.


## <font color="Orange">**3. Core processing**</font>

>**Note before processing:** The given figures and data seem to suggest the 10-bit ADC, not 12 bit as given. The count and the voltage are related to each other as:
>
>$$
>\rm Count = \frac{Voltage}{Reference Voltage} \times MaxCount,
>$$
> 
>$$
>\rm MaxCount = 2^{nbit} - 1
>$$
>
>In the figures, the voltages is around 2.5 V, and the count is around 500. If 12 bit, MaxCount=4095, so reference voltage should be about 2.5/(500/4095) ~ 20 V. Almost no standard microcontroller can directly accept a 20 V reference voltage. If 10 bit, MaxCount=1023, so reference voltage should be about 2.5/(500/1023) ~ 5 V, which is acceptable.
>In the following analysis, I use reference voltage of 5 V and 10-bit ADC.


### **Integrity Audit**

Before any further processing, each of the signals is checked for possible faults. A recording that fails here is flagged and excluded from the QC-passed set, but it is never silently dropped. 

| Check | Column | Fail condition |
|---|---|---|
| Missing values | `n_nan` | any NaN or non-finite sample |
| ADC range | `out_of_range` | any sample below 0 or above 1023 (10-bit ADC, 5 V reference) |
| Saturation | `at_hi_frac`, `at_lo_frac` | more than 1% of samples at 0 or 1023 |
| Flat segments | `longest_flat_s` | a run of identical consecutive samples longer than 0.2 s (sensor disconnect or stuck ADC) |

Other parameters to record: 
- Length: `duration_s`, `n_samples`
- Statistics: `max_count`, `min_count`, `mean_count`, `median_count`, `std_count`

### **Preprocessing and Band-pass Filtering**

- **Why linear detrend?** At the start of the recording the signal climbs, for example, from 2.42 V to 2.5 V, and finger pressure can also make it wander slowly up or down. This slow drift is not the heartbeat, so we remove it.
The band-pass filter (Butterworth) would remove most of this drift anyway. Detrending first just makes the filter behave better at the start and end of the recording. This is hence an optional step.

- **Why decimate?** The sampling rate is 2175 Hz, while heartbeat is about 1-2 beats/second. Most of those samples carry no extra information. Keeping every 10 sample gives 217.5 Hz, and still capture the pulse shape well. Now we have 10 times less data to process, and the slow 0.5 Hz filter works more reliably.

- **Why bandpass filter?** to keep only the frequencies where the heartbeat live, typically from 0.5 Hz to 8 Hz (too hard cut could remove features). Use both forward and backward filter to keep peaks at their true positions.


### **Segmentation**
This is to split each recording into WIN_S-long windows with a WIN_STEP_S-size step. For each window one checks whether its variation is an outlier compared with the rest of the recording. A flagged window is a candidate to ignore.


(in progress)

## <font color="Orange">**4. Feature extraction**</font>
(in progress) 

## <font color="Orange">**5. Machine Learning Modelling**</font>
(in progress)