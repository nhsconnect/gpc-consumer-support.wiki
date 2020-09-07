## Clinical relevance
The medicationSearchFromDate identifies the start date of the requested medications search period. An end date cannot be requested, so that all searches go to the end of the patient’s record.

## Associated hazard

## Overview of how GP Connect supports this
## GP Connect data items

## GP Connect test data examples

The scenario below represents how a selection of acute and repeat medications is returned based on the search date in the request. 
Medications that have been greyed out are not returned in the response because the associated end date is prior to the medicationSearchFromDate, which is this example is 01/03/2018.

![](https://gpc-structured-1-5-0.netlify.app/images/access_structured/data_filter_scenario2.jpg)

## Related items

Additional scenarios using different medicationSearchFromDate values can be found here: https://gpc-structured-1-5-0.netlify.app/accessrecord_structured_development_retrieve_patient_record.html#medication-search-date
