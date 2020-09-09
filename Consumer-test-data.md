## ----Please note this page is currently under construction----

# Clinical test data
The [GP Connect demonstrator](https://orange.testlab.nhs.uk/) test data is designed to reflect a variety of data statuses and permutation rather than to be clinically correct. The test data is intended to expose features of the FHIR resources to support technical and clinical testing of the consumer systems prior to and during assurance. The test data will evolve with changes in the specification or additional scenarios identified to support testing. It is not intended to cover every data permutation but to provide a useful, cross-section of common cases. Some scenarios may be specific to some providers but not all.

This page lists the medication included in the test data and describes some of the features the record will demonstrate. The full details of each record can be seen in the supporting [Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/raw/master/AR%20Structured%20p1%20consumer%20test%20data%20v0.6.xlsx) spreadsheet, which has the data extracted from the JSON response in a more readily viewable format. Reference values are included in the hidden columns to make it easier to find the medication in the JSON file if required.

## Displaying medications to users

Which fields do I need to display to my users?
 
If I need to display the prescription type what types are there?

[Learn more > ](https://github.com/nhsconnect/gpc-consumer-support/wiki/Display-medications-to-users)

## Using search and filters

How does the date filter work?

How do I know what the patient's current meds are?

[Learn more > ](https://github.com/nhsconnect/gpc-consumer-support/wiki/Use-search-and-filters)

## Understanding the medication prescribing and dispensing process

How do I find out if a patient has taken a med before? Were there any issues? 

How do I know if the medication wasn't prescribed by the GP practice? 

How do I know if patient's dosage/medication item has changed over time? 

How do I know if the medication was dispensed/taken? 

How are repeat-dispense meds represented?

How should I interpret information about repeat courses?

[Learn more > ](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process)

## Handling different types of medication and device

How should I process medications that are not SNOMED coded? 

How are medical devices treated in GP Connect?

[Learn more > ](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handle-different-types-of-medication-and-device)

## Handling stopped medications and allergies

How should I handle stopped/discontinued medication? 

How do I know if the patient is allergic to the medication?

[Learn more > ](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handle-stopped-medications)

# Interoperability test data
The interoperability test data will be used to test your consumer system against all of the requirements in the SCAL.
The data can be found in [Test Data](https://github.com/nhsconnect/gpconnect-provider-testing/tree/master/Data). The artefacts presented here will allow you to identify the various permutations of data present in the demonstrator for you to exercise your product and use for technical assurance.
* Test Suite Prerequisites.xlsx
* NHSNoMap.csv 



