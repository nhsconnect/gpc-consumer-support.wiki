## Clinical relevance
The medicationSearchFromDate identifies the start date of the requested medications search period. An end date cannot be requested, so that all searches go to the end of the patient’s record.

## Associated hazard

None identified

## Overview of how GP Connect supports this


## GP Connect data items

Restrict medications returned on or after the date specified. Rules:
If the medicationSearchFromDate is not specified, all medication will be returned.
If the medicationSearchFromDate is populated, all medications which are active on or after the medicationSearchFromDate MUST be returned.
medicationSearchFromDate MUST be populated with a date less than or equal to the current date.
medicationSearchFromDate MUST be populated with whole dates only (for example, 2017-02-01) - that is, no partial dates, or with a time period or offset.

## GP Connect test data examples


 {  
          "name": "includeMedication",  
      "part": [  
        {  
          "name": "medicationSearchFromDate",  
          "valueDate": "2018-03-01"  
        }  
      ]  
    }  

The scenario below represents how a selection of acute and repeat medications is returned based on the search date in the request, as shown above. 
Medications that have been greyed out are not returned in the response because the associated end date is prior to the medicationSearchFromDate, which in this example is 01/03/2018.

![](https://gpc-structured-1-5-0.netlify.app/images/access_structured/data_filter_scenario2.jpg)

## Related items

Additional scenarios using different medicationSearchFromDate values can be found here:  
https://gpc-structured-1-5-0.netlify.app/accessrecord_structured_development_retrieve_patient_record.html#medication-search-date
