For each dataset we will provide name, location, size, encoding, availability of an API, timescale, etc. 
We will do this in the wiki (rather than in the README.md of each directory) because the wiki is easier to edit. I think that the README.md should contain info about the scripts in the directory.

# WFP Datasets

Both VAM and mVAM collect data. mVAM is through the mobile phone, so ...

Info about the different indicators (rCSI and FCS) is below, should this be moved to a different page? 

**Coping strategies index (CSI)** – A quick and simple indicator of household food insecurity behaviour that reveals how households manage or cope with shortfalls in food consumption. Two CSI have been proposed in the literature: a context-specific CSI and a reduced CSI. While the first is based on a series of context-specific strategies and contextspecific severity scores, the second always relies on the same short list of (five) coping strategies and the same severity weights.)

The **“Food consumption score” (FCS)** is a score calculated using the frequency of consumption of different food groups consumed by a household during the 7 days before the survey. (‘how many days in the last 7 days did your household eat xx?’). There are standard weights for each of the food groups that comprise the food consumption score. More info is in https://www.wfp.org/content/meta-data-food-consumption-score-fcs-indicator. Range is between 0 and 112. The standard thresholds are <=21 FCS (poor consumption), 21.5 to 35 (borderline consumption), >35 (acceptable consumption).

##Food prices

They gather lots of data about the market prices in different markets
* location: http://vam.wfp.org/sites/data/WFPVAM_FoodPrices.csv
* size: over 600k lines. Food price per month per makret per category
* type: CSV
* encoding:
* timescale: from ... until ...
* Extra info: note that sometimes you have different sources of prices for a single country
* Columns requiring further explanation: None
* Location of scripts: https://github.com/datamission/WFP/tree/master/Datasets/WFP-Food-Prices
Note that this can already be visualised at http://foodprices.vam.wfp.org/Default.aspx. 


## Survey data

Note that for the survey dataset you need to sign an NDA. The location of that dataset will only be given to you after you sign it. Ask an organiser for more info!

#Other datasets

Other datasets might be useful, see GDELT
IFPRI
Aid (e.g. IATI)
FAO datasets

