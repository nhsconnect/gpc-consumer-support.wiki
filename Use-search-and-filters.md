## How does the date filter work?

Medications can be requested for a given period - for example, a date in the past until today's date or, alternatively, all medications can be requested regardless of date.
If a date range is required, the [medicationSearchFromDate](https://gpc-structured-1-5-0.netlify.app/accessrecord_structured_development_retrieve_patient_record.html#medication-search-date) field is used to identify the start date of the requested medication's search period. An end date cannot be requested so that all searches go to the end of the patient’s record. This ensures that all current and future medications are returned and are not missed for all searches carried out.

The rules for restricting medications returned on or after the date specified are:  
* if the medicationSearchFromDate is not specified, all medications will be returned  
* if the medicationSearchFromDate is populated, all medications which are active on or after the medicationSearchFromDate MUST be returned  
* medicationSearchFromDate MUST be populated with a date less than or equal to the current date  
* medicationSearchFromDate MUST be populated with whole dates only (for example, 2017-02-01) - that is, no partial dates, or with a time period or offset 

#### GP Connect FHIR&reg; elements

When the medicationSearchFromDate parameter is set:
* all medications which are active on or after the medicationSearchFromDate MUST be returned
    * a medication is considered active between its effective.start and effective.end (inclusive)
        * when a medication does not have an effective.end:
            * an acute medication is considered active on its effective.start only
            * a repeat medication is considered on-going and is active from its effective.start
            * when a medication is not defined as an acute or repeat it MUST be treated as repeat

#### GP Connect test data examples

**Generic data visual example:**

The scenario below represents how a selection of acute and repeat medications is returned based on the search date in the request.
Medications that have been greyed out are not returned in the response because the associated end date is prior to the medicationSearchFromDate, which in this example is 01/03/2018.

![](https://gpc-structured-1-5-0.netlify.app/images/access_structured/data_filter_scenario2.jpg)

* See more [visual examples](https://gpc-structured-1-5-0.netlify.app/accessrecord_structured_development_retrieve_patient_record.html#medication-search-date)

**Test data example (provided test data):**

![](https://github.com/nhsconnect/gpc-consumer-support/blob/master/images/AR%20Structured%20p1%20consumer%20test%20data%20v0.6.png)

Below shows the expected results from the above test data. However, note that the demonstrator may not support all searches.

![](https://github.com/nhsconnect/gpc-consumer-support/blob/master/images/AR%20Structured%20p1%20consumer%20test%20data%20v0.6%20Search%20Results.png)

#### Associated hazards

None identified

## How do I know what the patient's current meds are?

In primary care, there is no consistent definition of what medications are current. Each of the GP system suppliers defines it slightly differently and in some clinical systems it is also configurable, so can vary from practice to practice that have the same system.

The GP Connect clinical team has suggested that medications that have had issues with an effective period spanning the last 12 months could be considered as the current medications. However, there are certain medications that may not have been issued in the last 12 months. There are also medications that are prescribed for the patient to have available - for example, adrenaline self-injectors that can have a shelf life of longer than 12 months. There is no easy way, therefore, to have every possible medication displayed without including excessive medications a patient is no longer taking.

This would take into account any medications that may have in theory reached the end of the course, but which the patient may still be taking. It is reasonable to assume that if a medication has not been issued in over 6 months then it is no longer current.

#### GP Connect FHIR&reg; elements

[Medication Request](https://gpc-structured-1-5-0.netlify.app/accessrecord_structured_development_medicationrequest.html)

#### GP Connect test data examples

* Clarithromycin 250mg tablets
* Salbutamol 100micrograms/dose inhaler CFC free 
* Timolol 0.25% eye drops
* Omeprazole 20mg gastro-resistant capsules 

#### Associated hazards

Hazards 55 and 84 

## Quick links

**Test data files**

* [Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/AR%20Structured%20p1%20consumer%20test%20data%20v0.6.xlsx)
* [Hazard log](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/GP_Connect_Hazard_Log_Consumers_v0.8_DRAFT.xlsx)

**Test data help pages**

* [Home - Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-test-data)
* [Building a user interface](https://github.com/nhsconnect/gpc-consumer-support/wiki/Build-user-interface)
* [Understanding the medication prescribing and dispensing process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process)
* [Handling different types of medication, terminologies and devices](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handle-different-types-of-medication-and-device)
* [Handling stopped medications and allergies](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handling-stopped-medications)
