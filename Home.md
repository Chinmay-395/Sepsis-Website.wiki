# Sepsis Diagnostic System

## What is the project about

* Problem Definition: Creating an AI which leverages Expert-System to make critical decisions during and after prediction of sepsis
    * Objective:
        1. Early prediction of Sepsis
        2. Analysis on real-time dataset 
        3. Build an Expert-System using fuzzy-logic to ***analyze the severity of sepsis***
        4. Creating a data-visualization website for patients and doctors in **real-time**
        5. Fundraisers for patient’s using patreon [or stripe or other APIs]


* Parameters:-
    Gender, age, heart rate, O2Sat, temperature, blood pressure, respiration rate, mean arterial pressure, fraction of inspired oxygen, hospital admission time, intensive care unit length of stay.

## **Features**
1. Data analytics and visualization of patient data in real-time 
2. Early prediction of sepsis using ML
3. Creating an Expert System and making decisions
4. Fundraisers for patient’s using Patreon [or stripe or other APIs]
5. Website and mobile-app interface
6. Doctor-Patient Chat-app
7. Real-time Notifications

## **Working** 
[The architecture of the project](https://drive.google.com/file/d/1cmQH4Ffg2AdxsBmIgRlgdGodf2MWQjEO/view?usp=sharing)
* To simulate a patient's data, we use a hospital-user to authenticate the websockets, that sends the data of a patient in real-time.
* The system will check the status of the patient NO_SEPSIS, SEPSIS_PREDICTED, SEVERE_SEPSIS, SEPTIC_SHOCK, CURED
* begin to monitor the patient’s 7 key features and would display the same data in a graphical format on the website for data analytics and visualization.
* ML-model for early prediction of sepsis runs periodically on the incoming data
* If the patient is concluded by the ML-model as sepsis-positive it will immediately trigger the expert-system 
    * to provide treatment based on the data that has been collected so far.
    * To determine the severity of sepsis (which can be either severe sepsis or septic shock)
        * if severe sepsis 
            * This would be prompted the concerned doctor and the hospital to monitor COD, ARDS & Organ failures
        * if septic shock
            * This would be prompted the concerned doctor and the hospital to monitor BP, Increased Lactate, Urine Test, Prolonged capillary refill, Body temperature. 
    * A doctor’s role would be to govern the possible decisions made by Expert-System and rectify them based upon a multiple-choice questionnaire