![Mock up of medical record](https://github.com/nhsconnect/gpc-consumer-support/blob/master/images/Meds_mockup.png)

The image above shows one way that medications retrieved from GP Connect may be represented to your users.

It's split into 4 different sections so the user/clinician who is interpreting the data can easily find the data they need. It also allows for the detail about each medication to be different depending on the heading it is under, which makes it possible to provide more relevant information to the clinician - for example, the discontinued repeats contains fields for when the medication was stopped and why it was stopped.

For repeats, it is possible to see when the drug was last issued and how many times it has been issued but does not clutter the screen with details of every repeat issue.

## Which fields do I need to display to my users?

In the majority of circumstances, the fields displayed on the diagram above would be obligatory when displaying medication data (with the possible exception of prescriber).  

The fields you need to display to your users will depend on the use case that your product has been built for. Ultimately it should be the clinicians/users of the application who dictate what it is they need. However, to do this they must first understand what is available. 

The [GP Connect specification](https://gpc-structured-1-5-0.netlify.app/accessrecord_structured_development_medication_resource_relationships.html) describes the process of prescribing in primary care and is a good place to start, as well as offering further guidance and details of the data available in each of the resources.

When working with your users to build your application some things to consider are:

* how can you make the information concise and easy to navigate?
* what are the key things your users need to know?
  * how recently a medication was issued
  * whether a medication was stopped due to an allergy
  * what is an appropriate time frame for the information to cover?
* what level of detail do your users need?
* will the application have different use cases that need different views of the data?

The better you understand how the application will be used, the more appropriate your design can be. The diagram above is one example of how medications data may be displayed and would be appropriate for a use case such as out of hours (OOH) care or for a clinician in secondary care to see what medications a patient is taking.

#### GP Connect FHIR&reg; elements

All elements in [Medication](https://gpc-structured-1-5-0.netlify.app/accessrecord_structured_development_medication.html), [Medication Statement](https://gpc-structured-1-5-0.netlify.app/accessrecord_structured_development_medicationstatement.html) and [Medication Request](https://gpc-structured-1-5-0.netlify.app/accessrecord_structured_development_medicationrequest.html).

#### GP Connect test data examples

All the items in the 2 medications records should be used to develop a user interface to ensure all variations of data produced by GP Connect are accommodated and displayed to the user where necessary.

#### Associated hazards

Hazards 11, 51, 52

## If I need to display the prescription type what types are there?

There are 4 different types of prescription:
 
* Acute
* Delayed prescribing (a different type of acute)
* Repeat 
* Repeat dispensing

The diagram above is an example of how these might be displayed. In the view presented above, the 2 acute types are grouped together.
 
Any stopped repeat or repeat dispense drugs are separated out so the date and reason they were stopped is easily visible.

There are many options for displaying the data and it will come down to what is best for your users.

#### GP Connect FHIR&reg; elements

[MedicationRequest.extension[prescribingAgency]](https://developer.nhs.uk/apis/gpconnect-1-2-2/accessrecord_structured_development_medicationstatement.html#extensionprescribingagency)

#### GP Connect test data items

All the items in the 2 medications test records are relevant to how to categorise medications.

#### Related hazards

Hazards 11, 51, 52

## Quick links

**Test data files**

* [Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/AR%20Structured%20p1%20consumer%20test%20data%20v0.6.xlsx)
* [Hazard log](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/GP_Connect_Hazard_Log_Consumers_v0.8_DRAFT.xlsx)

**Test data help pages**

* [Home - Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-test-data)
* [Using search and filters](https://github.com/nhsconnect/gpc-consumer-support/wiki/Use-search-and-filters)
* [Understanding the medication prescribing and dispensing process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process)
* [Handling different types of medication, terminologies and devices](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handle-different-types-of-medication-and-device)
* [Handling stopped medications and allergies](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handling-stopped-medications)