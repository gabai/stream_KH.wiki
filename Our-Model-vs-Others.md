# Model Validation
To validate our model we had to modify parameters constantly following the best literature, clinician feedback and most recently using local cases. 

|Model|Date|Group|Method|Source|
|---|---|---|---|---|
|Cuomo's|4/1/20|McKinsey|Unknown (Appears like SEIR)|Not Published|
|White House|3/31/20|Unknown|Unknown, IHME|Not Published|
|IHME|3/26/20|IHME|Mixed Effect Linear Model|https://covid19.healthdata.org/projections|
|CHIME|3/17/20|UPenn Predictive Healthcare Team|SIR Model|https://penn-chime.phl.io/|
|Gabriel Goh|3/21/20|N/A|SEIR Model|https://gabgoh.github.io/COVID/index.html|
|Our Model|3/22/20|UB Clinical Informatics|SEIR with adjusted R0|https://khcovid19.herokuapp.com/|

Adjusting our models parameters to available models, we can observe the following differences:
* Of note, IHME used resources capacity.

|Model|Peak Days|Peak Cases|Peak Admissions|Peak Census Inpatient|Peak Census ICU|Peak Ventilators|Total Deaths|
|---|---|---|---|---|---|---|---|
|Cuomo's - McKinsey|April ~30|---|---|110,000 admissions|---|75,000 ventilators|---|
|White House|---|---|---|---|---|---|
|IHME - NYS|April ~10|---|---|75,000 beds|12,300 beds|9,800 ventilators|16,000|
|UPenn CHIME - SIR|---|---|---|---|---|---|
|Gabriel Goh - SEIR|---|---|---|---|---|---|
|Our Model - SEIR|---|---|---|---|---|---|
|Our Model - Adjusted|May ~15|---|---|---|---|---|



## Cuomo's Model (Mckinsey) 4/1/20 vs Our Model

## White House Model 3/31/20 vs Our Model

## IHME Model vs Our Model

## UPenn vs Our Model
Version:
First version: Originally used SIR model. Exposed individual included in our model created an additional lag time of 5.8 days for known incubation period. 
The original model did not include social distancing. Later, the model included social distancing for an overall disease curve without being able to specify a time point of intervention. 

## Gabriel Goh Model vs Our Model
Gabe's model uses the SEIR model as ours. Overall the distribution of appears to be similar when adjusting the parameters. We do see some differences that we incorporated to our model. Gabe's model only includes one intervention that would change R0-Rt. We included a step wise approach of social distancing based on observed community characteristics. 

## Peak Admissions
|Model|SEIR|SEIR R0|
|---|---|---|
|Cuomo's - McKinsey|---|---|---|
|White House|---|---|---|
|IHME - NYS||---|---|---|
|UPenn CHIME - SIR|---|---|---|
|Gabriel Goh - SEIR|---|---|---|

## Peak Census - Inpatient
|Model|SEIR|SEIR R0|
|---|---|---|
|Cuomo's - McKinsey|---|---|---|
|White House|---|---|---|
|IHME - NYS||---|---|---|
|UPenn CHIME - SIR|---|---|---|
|Gabriel Goh - SEIR|---|---|---|

## Peak Census - ICU
|Model|SEIR|SEIR R0|
|---|---|---|
|Cuomo's - McKinsey|---|---|---|
|White House|---|---|---|
|IHME - NYS||---|---|---|
|UPenn CHIME - SIR|---|---|---|
|Gabriel Goh - SEIR|---|---|---|

## Peak Census - Ventilated
|Model|SEIR|SEIR R0|
|---|---|---|
|Cuomo's - McKinsey|---|---|---|
|White House|---|---|---|
|IHME - NYS||---|---|---|
|UPenn CHIME - SIR|---|---|---|
|Gabriel Goh - SEIR|---|---|---|