The main objective of the this project is to design and develop a mobile application for Android that allows to collect an ECG signal using a VitalJacket and develops a simple report, presenting some features of interest, to evaluate the user's heart condition. The three different end-users for the app are the patient, doctor and coach.

The project was divided in four main sprints, as represented on the figure 1, developing a Gantt diagram to organize the project development and manage the time required in each task.

![gantt](https://github.com/user-attachments/assets/6643193e-5e47-4250-908d-9d55a4adf583)



Use Cases Diagram 

As shown in the figure 2 and mentioned before, the android application developed was designed for three different stakeholders:

- The patient, that needs to be able to start and finish his own workout activity, see the history of previous reports, see the medical information provided by his doctor and the working plan by his coach.
- The doctor, that needs to see the ECG signal acquired from the VitalJacket, see key features as Heart Rate Value (HRV) and T invertion, and also add new prescriptions and a diagnosis according to the signal analysed and received.
- The coach, that needs to see the signal from the VitalJacket and also the medical information provided by the respective doctor. He also needs to add new exercises to build the patient's working plan, according to the ECG signal and the prescriptions from the doctor

Both the coach and doctor also have access to the list of patients that were assigned to them.
All of the stakeholders also have access to their own profile and each other's profile. One can also edit its own profile information.

![dcau](https://github.com/user-attachments/assets/05543ea4-3864-4ebd-93f0-f2e00add8460)


Information Workflow 

In the projected system, the information flows between the patient, doctor and coach ensuring a proper diagnosis and workout plans adjustments, in order to improve the patient's health outcomes (figure 3).

Starting in the Patient's swimlane, the patient begins their workout session. When completed, the system collects the necessary data for analysis and a report is generated. This report can be seen both by the doctor and coach.

By evaluating the metrics provided by the report, the doctor can determine a diagnosis and prescribe medicines accordingly. If the submited information is valid, the diagnosis and prescriptions are shared and can be seen both by the patient and the coach.

The coach can access both the ECG and the diagnosis provided by the doctor. Taking this information in consideration, the coach can submit the propor exercises tailored to the patient's condition. These exercises can be seen by the patient, ensuring a personalized approach to their training.

![workflow (1)](https://github.com/user-attachments/assets/f18f6370-8fc7-4987-9123-816274ac4fde)

Mockups 

For a better and organized development, firstly the application was designed in Figma, prototyping the main views of the three stakeholders, its' buttons, colors, connections and functionalities, to clear ideas and start the development process.

In figure 4, it's presented the general overview of the screens developed.

![figma_mockups](https://github.com/user-attachments/assets/a5129b67-29d1-46f5-a35d-bae1a1103ff1)

Figma link: https://www.figma.com/design/iZqNatHO56PhvS5LXf6P5i/Heartlete?node-id=1669-162202&p=f&t=uFcuYTfbZ7dXA9s2-0