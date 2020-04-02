# Model Explanation
We started by analyzing different disease models that were proactively created by individuals and different institutions. We first explored the model by Penn Medicine (https://penn-chime.phl.io/) which used a SIR model to estimate admissions and hospital census for inpatient, icu and ventilated patients. This was a great start as it provided an interactive way to modify the parameters based on your population and mitigation efforts. Similarly, we reviewed a disease model created by Gabriel Goh at UC Davis (https://gabgoh.github.io/COVID/index.html) that utilized the SEIR model, first discovered through Tomas Pueyo's article (https://medium.com/@tomaspueyo/coronavirus-the-hammer-and-the-dance-be9337092b56).

The SEIR model was chosen above the SIR model, since it allows us to model a latent period.  Multiple papers have cited that COVID-19 has an incubation period of approximately 5 days (https://annals.org/aim/fullarticle/2762808/incubation-period-coronavirus-disease-2019-covid-19-from-publicly-reported).  Latency tends to decrease the initial growth rate by delaying the start of an individual's infectious period.

Even with these disease modeling tools, some of the numbers did not make clinical or mathematical sense, for example: getting 5K admission per day in a small city was unlikely, and the models did not match timelines observed in other countries. Since these models are deterministic, they are highly dependent on parameter choice, and therefore, different cities will need to specify appropriate social distancing and ICU rates based on their population.

So what did we do, we combined the best of both and created a model that best fits our region. We used the user-friendly user web-app distributed by the PHT team at UPenn and modified the SIR model to a SEIR model. We consider that the Exposed population have an important role in disease transmission as does the incubation period, this extends the curve to a more realistic scenario. After creating the SEIR model, we estimated the different parameters based on literature that was coming out from China, South Korea and Europe. More recently we've been updating our parameters from new information from the UK and the US.

The first COVID-19 case in New York State was reported on March 1st and three cases were reported in Erie County, NY on March 16th. New York State was aggressive with state-wide interventions such as closing educational facilities on March 18th, closing non-essential services on March 20th and issuing a stay at home order on March 22nd.

We further modified our disease model to include a beta decay at different time points of the disease curve. This step-wise approach of social distancing was not included in most disease models and did not represent the expected change in the disease curve. Either a model showed the overall curve with some effect of social distancing or none at all. See the parameter page for specified social distancing parameters. Some models have also updated to include mitigation interventions (UPenn).

# Model Specification:

<img src="https://render.githubusercontent.com/render/math?math=\frac{ds}{dt}=-\rho_t \beta SI/N" width="200">
 <br>
<img src="https://render.githubusercontent.com/render/math?math=\frac{de}{dt}=\rho_t \beta SI/N - \alpha E" width="215">
 <br>
<img src="https://render.githubusercontent.com/render/math?math=\frac{di}{dt}=\alpha E - \gamma I" width="145">
  <br>
<img src="https://render.githubusercontent.com/render/math?math=\frac{dr}{dt}=(1-f) \gamma I" width="150">
  <br>
<img src="https://render.githubusercontent.com/render/math?math=\frac{dd}{dt}=f \gamma I" width="105">
<br>
where <img src="https://render.githubusercontent.com/render/math?math=t=\{0,1,2}" width="215"> represents the phase-adjusted beta decay with the first phase set at two weeks, the second phase set at one week, and the third phase set for the remaining time period.  Here, <img src="https://render.githubusercontent.com/render/math?math=\rho" width="215"> represents the rate of decay.  In addition, a fatality compartment was added with <img src="https://render.githubusercontent.com/render/math?math=f" width="215"> representing the fatality rate. <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{\gamma}" width="215"> is defined as the mean infectious period and <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{\alpha}" width="215"> is the mean incubation period. <img src="https://render.githubusercontent.com/render/math?math=\beta" width="215"> is the rate of transmission.  

Here, we define <img src="https://render.githubusercontent.com/render/math?math=R_0=\frac{\beta}{\gamma}" width="215"> where <img src="https://render.githubusercontent.com/render/math?math=\beta" width="215"> can be written as <img src="https://render.githubusercontent.com/render/math?math=\beta=\frac{(\lambda + \alpha)(\lambda + \gamma)}{\alpha}" width="215"> where <img src="https://render.githubusercontent.com/render/math?math=\lambda" width="215"> is the intrinsic growth rate.  









