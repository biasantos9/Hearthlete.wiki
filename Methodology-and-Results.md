# Signal Acquisition

For this project, the selected device to acquire the ECG signal was the VitalJacket. This wearable aligns well with the concept of the proposed project, as it is a versatile and certified t-shirt, with sensors incorporated, that can be easily used by athelets in a huge variety of scenarios.

To collecte the signal a 3-eletrode system was used (figure 1)(RA - right arm, LA - left arm and LL - left leg). The eletrodes record the small voltage changes as potencial difference, which are latter transposed into visual tracing, they were placed in the chest wall equidistantly from the heart to ensure accurate results. [1]

![leads](https://github.com/user-attachments/assets/8de490e8-0e2f-45af-9c91-14df54acea25)

The bluetooth connection between the Android device and the VitalJacket was established, ensuring that data was collected only after the connection was well configurated. To achive this, some changes were made to the Android Manifest, so that the bluetooth connection is enabled (figure 2).

![bluetooth](https://github.com/user-attachments/assets/d00df20d-775f-486f-88d8-048cafe73d1e)

The BioLib library (figure 3) provided by the teacher, which is composed of distinct activities and functions designed to establish the bluetooth connection, also played a crucial role to create the desired connectivity with the Android device. It's important to notice that this library was also used in signal processing, helping to determine some of the desired metrics, such as bpm (beats per minute) and to identify the positions of the R peaks.

![biolib](https://github.com/user-attachments/assets/7c8c1a9a-3a68-42ef-928f-d34b56ad9e44)

References

[1] Cadogan, Mike. “ECG Lead Positioning • LITFL Medical Blog • ECG Library Basics.” Life in the Fast Lane • LITFL • Medical Blog, 31 Jan. 2019, https://litfl.com/ecg-lead-positioning/


