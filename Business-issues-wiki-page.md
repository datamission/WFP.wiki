# Project topics

## 1. Analysis – Higher resolution estimations of food security

mVAM collects data on participants’ region, district, and sometimes even city, but due to the sample sizes in most of the countries mVAM surveys are only representative at the regional level. However, WFP operation managers would often benefit from information at a more granular level, to identify areas with high food insecurity and design effective programmes to assist the most food insecure populations. 

Due to the costliness of conducting surveys, WFP would like you to explore the possibilities of increasing the resolution of the food security estimates without having to collect more data, by using innovative data science, statistical models, or machine learning techniques. WFP has selected Yemen and Sierra Leone where mVAM currently collects data. Some helpful directions to consider are:

* Every couple of years, WFP also conducts more granular, comprehensive face-to-face food security assessments (CFSS) which could potentially be combined with the mVAM data. As an example of combining census and survey data to obtain better estimates, you can see the WFP report for “small area estimates” in [Nepal](https://www.wfp.org/content/nepal-small-area-estimation-poverty-caloric-intake-and-malnutrition-september-2006). 
* WFP and the Food and Agricultural Organization (FAO) each conduct market monitoring to collect food prices of important commodities. Combining price datasets and household surveys is worth exploring. In Sierra Leone, WFP collected prices through both market visits and mVAM mobile surveys. 
* Satellite derived data is often very granular and can potentially be highly correlated with food security indicators. Some examples are: access to roads/markets, night lights, or vegetation index (see: Bayesian geostatistics and the work of [WorldPop](http://www.worldpop.org.uk/resources/docs/Poverty-mapping-report.pdf) to map poverty).

The following datasets are provided though teams are invited to use additional data sources:

Yemen
* WFP mVAM Household Voice survey August-April 2016 _Will be provided at event_
* WFP Comprehensive Food Security Survey (CFSS) March-April 2014 _Will be provided at event_
* [WFP Food Price Data March 2009 - March 2016](https://github.com/datamission/WFP/wiki/Datasets-wiki-page#food-prices)
* FAO Food Price Data July 2015 -March 2016 _Uploaded soon_
* DHS 2013 _Uploaded soon_

Sierra Leone
* mVAM Household and Price SMS survey _Will be provided at event_
* [WFP Food Price Data Aug 2012- May 2015 and market locations](https://github.com/datamission/WFP/wiki/Datasets-wiki-page#food-prices)
* WFP CFSVA _Will be provided at event_
* FAO Food Price Data January 2013-May 2015 _Uploaded soon_
* DHS 2013 _Uploaded soon_
 
Note: If teams do not have enough time to develop a robust method to produce higher resolution estimates, WFP is very interested in knowing all the additional information that could come from combining mVAM datasets with other relevant datasets.

## 2. Online Decision-Making Tool for WFP Managers 

For data to feed into decision-making, presentation is crucial. WFP managers in country offices have very little time to read long, detailed, and overly technical reports. They need to be able to consume information quickly, and the insights have to be actionable - combining clear visuals with short explanatory text. In addition, the goal of mVAM is to provide insightful food security information quickly - necessitating a quick turnaround from when analysts receive the data to when they publish an update for WFP managers, donors, and the wider humanitarian community. 

Currently, mVAM produces detailed, [static updates](http://vam.wfp.org/sites/mvam_monitoring/yemen.html), that take a long time to produce and format. WFP is currently building an online dashboard that will be presented at the event, but the mVAM component has yet to be developed. mVAM has experimented with online data visualization, for example for the case of [Yemen](http://vam.wfp.org/mvam_monitoring/hdx_geochart.html?iframe&width=960), but this tool would overload managers with information.

mVAM is thus looking to design an online decision-making tool for managers to fit into the WFP Dashboard. Teams are invited to design a tool to quickly visualize data, flag areas with problems, and present key messages in a clear, concise manner, so that WFP managers can seize results and make better decisions. Innovative ways of visualizing data are welcome. Remember though, data visualization is important, but it is not enough. The tool should also allow for displaying the key insights related to the graphs and other visuals. 

The tool should be able to deal with new rounds of data that come in frequently. The mVAM team only has limited amount of time to manually analyze and summarize the increasing volume of data collected. They would be particularly excited about solutions that automate as much of the process as possible - from producing visualizations to key findings. Ideally, analyst staff with minimal IT expertise should be able to update the tool.

To simplify matters for this challenge, teams can use aggregated data from Yemen and/or Sierra Leone in designing a decision-making tool.

Data:
See [here](https://github.com/datamission/WFP/wiki/Datasets-wiki-page#aggregated-data)

**Bonus - User Analytics Option (provided teams have spare time) **
Due to the massive diffusion through different channels, the mVAM team has little information about the profile of the people reading their reports, the information they are using, and the information they lack. An important feature of the report could be an efficient way to quantify and categorize different users as well as gather their feedback. 

# Data and biases

As with any kind of survey, many parameters can affect the data quality of mVAM estimates. Below is a list of the main biases that the mVAM team has identified.
 
_Bias due to Unrepresentative Samples_
* Selection bias: mVAM only surveys households that have access to a mobile phone and that are covered by the mobile network.
* Inclusion bias: Households with more phones have a higher probability of being sampled.
* Non-Response bias: Non-literate respondents might have difficulty using SMS.

_Bias due to Measurement Error_
* Question bias: Some questions might be difficult to understand over the phone or by SMS and might result in poor quality answers.
* Game bias: Some respondents might “game” the survey to get the incentive or quickly go through the survey.
* Operator bias: With voice calls, different operators might ask questions in a different way.
* Mode bias: Responses captured over the phone or by SMS differ from responses captured during a face-to-face interview.
* Learning bias: In panel surveys, households that have already taken the survey might answer differently than the ones that take the survey for the same time.
 
_Sampling Error and Survey Bias_
* Samples are sometimes small and do not produce reliable estimates.
* Rich and poor households might not provide answers consistent with each other.
 
Participants are expected to take into account these limitations when dealing with challenges described above. In particular, _methods to test or improve the data quality will be particularly valued by the jury._

# Hackathon guidelines

Teams – Teams should consist of 3-4 people with diverse backgrounds.
Who - If you have an idea for using World Food Program (WFP) data, want to contribute to WFP’s Zero Hunger mission, or just want to get familiar with the WFP then you can participate! All developers, statisticians, mathematicians, designers, data scientists, students, and citizens, are welcome to participate in the event.
Code - All used code should be open sourced. It is possible to: 1) use existing open source code; 2) write new code just for the hackathon; 3) both.

# Criteria to judge the project

The successful product (algorithm or tool) will be judged according to the following criteria:
* Creativity (for Challenge 2- sleek, professional look is also important)- 25%
* Replicability of the approach - 30%
* Easy to use solution - 30%
* Limitations expressed in a clear and transparent way - 15%