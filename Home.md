# Great Lakes Healthcare COVID-19 Disease Model

## Background

## Why are disease models so different?

Groups across the world and in the US have been working tirelessly to give close estimations of this pandemic. But everywhere you look, the numbers paint a grim or an optimistic picture about the future. It all depends on the variables commonly called parameters and the endless possibility of combinations.

To start we use know epidemiological disease models to project the total number of cases based on prior knowledge, literature and even prior pandemics. One of the most commonly used models is the "SEIR" or a variation of the same, the "SIR" model. These models take into account the following variables: Susceptible population, Exposed population, Infected population and Recovered population. The SIR model excludes the exposed population which provides a lag time based on the incubation period for the given disease studied, showing an accelerated pandemic. 

We were aware of the severity of this new virus, but never expected we would be on a constant rise of cases and deaths for months. That is why extreme efforts by government and the population need to be taken, for the famous: 'flatten the curve'. Because a small change in social interaction, testing or exposure can lower cases up to 60%. Social distancing has been the mainstay effort by most countries. Some of these interventions have been military, while other countries have been strongly impacted by COVID-19 as socio-cultural differences minimized the efficacy of social distancing. 

Closer to home, population density plays a big role in how disease is transmitted. Highly populated and dense areas such as New York City or San Francisco can easily present the worst case scenario of exponential disease growth. New York City has been the most impacted, efforts to control spread of COVID-19 have been blunted by a lack of social distancing and not present the most cases of any other country in the world. 

Here we present an analysis of different disease models initially evaluated and that are being presented by government officials. We also present a modified version of the SEIR models to include a step-wise approach to social distancing and fatality cases. We believe that our model presents a close approximation to the reality of the COVID-19 pandemic. 

# Our Model
We started by analyzing different disease models that were proactively created by individuals and different institutions. We first explored the model by Penn Medicine (https://penn-chime.phl.io/) which used a SIR model to estimate admissions and hospital census for inpatient, icu and ventilated patients. This was a great start as it provided an interactive way to modify the parameters based on your population and mitigation efforts. Great work by the Predictive Healthcare Team at UPenn. Similarly, we reviewed a disease model created by Gabriel Goh at UC Davis (https://gabgoh.github.io/COVID/index.html) that utilized the SEIR model, first discovered through Tomas Pueyo's great article (https://medium.com/@tomaspueyo/coronavirus-the-hammer-and-the-dance-be9337092b56). 

Even with these disease modeling tools, some of the numbers did not make clinical or mathematical sense, for example: getting 5K admission per day in a small city was unlikely, and the models did not match timelines observed in other countries. We are not saying the the models are wrong, like I mentioned, the models are dynamic and change depending on the parameters imputed, our city and your city will have different social distancing and different ICU rates. 

So what did we do, we combined the best of both and created a model that best fit our region. We used the user-friendly user interphase distributed by the PHT team at UPenn and modified the SIR model back to a SEIR. We consider that the **Exposed** population have an important role in disease transmission as well as the incubation period, as this extends the curve to a more realistic scenario. After creating the SEIR model, we estimated the different parameters based on literature that was coming out from China, South Korea and Europe. As of 3/31/20, these are the parameters in our model:



# Comparing Models