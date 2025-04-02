## Signal Acquisition

For this project, the selected device to acquire the ECG signal was the VitalJacket. This wearable aligns well with the concept of the proposed project, as it is a versatile and certified t-shirt, with sensors incorporated, that can be easily used by athelets in a huge variety of scenarios.

To collecte the signal a 3-eletrode system was used (figure 1)(RA - right arm, LA - left arm and LL - left leg). The eletrodes record the small voltage changes as potencial difference, which are latter transposed into visual tracing, they were placed in the chest wall equidistantly from the heart to ensure accurate results. [1]

![leads](https://github.com/user-attachments/assets/8de490e8-0e2f-45af-9c91-14df54acea25)

The bluetooth connection between the Android device and the VitalJacket was established, ensuring that data was collected only after the connection was well configurated. To achive this, some changes were made to the Android Manifest, so that the bluetooth connection is enabled (figure 2).

![bluetooth](https://github.com/user-attachments/assets/d00df20d-775f-486f-88d8-048cafe73d1e)

The BioLib library (figure 3) provided by the teacher, which is composed of distinct activities and functions designed to establish the bluetooth connection, also played a crucial role to create the desired connectivity with the Android device. It's important to notice that this library was also used in signal processing, helping to determine some of the desired metrics, such as bpm (beats per minute) and to identify the positions of the R peaks.

![biolib](https://github.com/user-attachments/assets/7c8c1a9a-3a68-42ef-928f-d34b56ad9e44)

## ECG Processing

After the data acquisition, the signal was processed for analysis and interpretation. Due to the wide variety of conditions from which the signal is acquired, it can be corrupted by different types of noise, sometimes originated by other physiological processes of the body, such as muscle activity artifacts. Another interference that is important to consider is the powerline interference [1]. Noise can also come from poor eletrical connections if the electrodes are not properly placed [2].

It's important to take in consideration the power spectrum of the constitutive waves of the ECG (figure 1), to ensure that the essencial spectral content to be analysed is preserved, while the unwanted components are suppressed [1].


![wavesfrequency](https://github.com/user-attachments/assets/d6aeff38-0e3b-493a-bc70-59a0b3e5f18a)

### Lowpass filter 

Eletromagnetic fields caused by the powerline represent a noise source in the ECG. They are characterized by a 50 or 60 Hz sinusoidal interference. This narrowband renders the analysis and interpretation of the signal more difficult, since new waveforms may be introduced, as well as, the low-amplitude waveforms become unreliable.

Therefore, a low-pass filter with a cutoff frequency of 50 Hz was applied, to eliminate the mentioned interference and preserve the remaining components of the signal [1].

![low](https://github.com/user-attachments/assets/cba85f73-f22c-4839-bfbe-8674dfcc709e)


### Highpass filter 

Another type of interference is the baseline wander, which is a respiration artifact. These kind of artifacts are characterized by frequency range below 0.5Hz. To overcome this, a high-pass filter can be applied, blocking frequencies from a specific frequency [2].

However, this type of filter can promote both amplitude and phase distortion on the low end frequency range. To try to overcome this issue, a zero-phase delay filter can be applied [2].

Therefore, a Butterworth highpass filter with zero-phase delay with a cutoff frequency of 0.5 Hz was applied to remove the baseline drift (figure 3).
![high](https://github.com/user-attachments/assets/06ed3871-ca9b-4352-9809-53e60d601c1b)

