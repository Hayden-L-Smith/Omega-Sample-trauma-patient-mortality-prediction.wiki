This repository presents information about a project on trauma patient mortality prediction based on using machine learning models versus Trauma Injury Severity Score (TRISS). Models were based on US National Trauma Database data for Calendar years 2007 and 2008 (convenience sample). Data were randomly split into training (70%) and testing (30%) datasets. Fitted models were examined using calibration curve plots fitted on test data. 

An omega sample was also constructed. This sample is a simulated dataset of every possible data combination possible in the super population for variables used in modeling (i.e., features used in TRISS). This dataset was then scored based on gradient boosting tree, artificial neural network, and TRISS models to predict trauma patient mortality. The sample serves as a look-up table with predictions. Table also lists the amount of support for each unique data combination in the training dataset.

________________________________________________________________________________________________________________

The following is the fitted calibration plot and an excerpt of the omega sample:

![Image](https://user-images.githubusercontent.com/32366642/214624883-800db14a-6f2d-4a2f-8568-61f51415d2ca.jpg)


____________________________________________________________________________________________________________________


Below are different code snippets for constructing analytic features used in this project

****R code for fitting a gradient boosting machine****

[Gradient Boosting Tree for Trauma Patient Mortality Plus Partial Dependence Plot (R Code).txt](https://github.com/Hayden-L-Smith/Omega-Sample-trauma-patient-mortality-prediction/files/10548211/Gradient.Boosting.Tree.for.Trauma.Patient.Mortality.Plus.Partial.Dependence.Plot.R.Code.txt)


****Python code for fitting an artificial neural network:****

[Neural Network for Trauma Patient Mortality (Python Code).txt](https://github.com/Hayden-L-Smith/Omega-Sample-trauma-patient-mortality-prediction/files/10547704/Neural.Network.for.Trauma.Patient.Mortality.Python.Code.txt)



****SAS code for fitting a calibration curve:****

[Calibration Curve for Trauma Patient Mortality (SAS Code).txt](https://github.com/Hayden-L-Smith/Omega-Sample-trauma-patient-mortality-prediction/files/10512729/Calibration.Curve.for.Trauma.Patient.Mortality.SAS.Code.txt)



****R code for constructing an __omega sample__****

[Constructing Omega Sample for Trauma Patient Mortality Project (R Code).txt](https://github.com/Hayden-L-Smith/Omega-Sample-trauma-patient-mortality-prediction/files/10547770/Constructing.Omega.Sample.for.Trauma.Patient.Mortality.Project.R.Code.txt)


_____________________________________________________________________________________________________________________

Following is the constructed __omega sample__ for this project with predictions based on a random 70% of 2007-8 data. The file can serve as a look-up table for probabilities of mortality given covariate combinations.


[Omega Completed Final Train Set.csv](https://github.com/Hayden-L-Smith/Omega-Sample-trauma-patient-mortality-prediction/files/10665375/Omega.Completed.Final.Train.Set.csv)

___________________________________________________________________________________________________________________

Aspects of this project were presented at the following conference and within the below listed publication:

****Conference:**** 

Smith HL, Hurdelbrink JR. Use of omega samples for black box prediction algorithms. Society for Epidemiologic Research (SER) 2023 Mid-Year Meeting, Virtual, February 27-March 3, 2023. 

****Journal:****

TBA