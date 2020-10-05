## How should I handle stopped (actively discontinued) medication?

Medications which have been stopped or discontinued may provide significant information which may influence prescribing decisions. All GP systems capture a date and a reason when medications are stopped.
A stopped or discontinued medication may provide details of adverse reactions to a medication although full details of allergies or adverse reaction are only available in the allergies and adverse reactions resource (further information below).
It may also indicate another reason that a medication was stopped, for example, that a medication was ineffective.
It is important that the consuming system can highlight stopped or discontinued medications where this is significant to its users.

GP Connect requires providers to return a 'stopped' status for all medications where a medication/medical device is stopped or discontinued and include a textual stop reason.
This status is to be used in all circumstances when the medication is stopped prior to the intended course completion not just for adverse circumstances as described above. 

#### GP Connect FHIR&reg; elements

The `stopped` status is found in the following status elements
- [MedicationStatement.status](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationstatement.html#status)
- [MedicationRequest.status](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationrequest.html#status)

The reason the medication was stopped or discontinued is found in the following element
- [MedicationRequest.extension(statusReason)](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationrequest.html#extensionstatusreason)

The reason may be text or coded.

#### GP Connect test data examples

There are several test records with a stopped status which represent different circumstances and element population.

Some examples are:

- Prednisolone 5mg gastro-resistant tablets
- Rosuvastatin 20mg tablets
- Fluoxetine 20mg capsules

#### Associated hazards

55

## How do I know if the patient is allergic to the medication?

To know what allergies a patient has the user/system must request the allergies from GP Connect. 

It may not be possible to add all allergies received by GP Connect to the sending system in the format they arrive. Thought needs to be given to how these degraded items are presented to clinicians. It may be possible to use these degraded items to trigger decision support in the consuming system, for instance preventing prescribing until they have been dealt with.

If a medication has been stopped by the GP then the reason and the date it was stopped will be available in the data model. The status of the medication will be set to stopped and the statusReason extension will be populated with the date and reason. 

Although the reason may sometimes be due to an allergy, in order to see all a patient's allergies these should be requested separately from the medications.

#### GP Connect FHIR&reg; elements

* [AllergyIntolerance](https://developer.nhs.uk/apis/gpconnect-1-2-2/accessrecord_structured_development_allergyintolerance.html)
* [MedicationRequest.extension[statusReason]](https://developer.nhs.uk/apis/gpconnect-1-2-2/accessrecord_structured_development_medicationrequest.html#extensionstatusreason)

#### GP Connect test data examples

All the items in the GP Connect allergies record.

#### Associated hazards

Hazards 2, 7

## Quick links

**Test data files**

* [Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/AR%20Structured%20p1%20consumer%20test%20data%20v0.6.xlsx)
* [Hazard log](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/GP_Connect_Hazard_Log_Consumers_v0.8_DRAFT.xlsx)

**Test data help pages**

* [Home - Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-test-data)
* [Building a user interface](https://github.com/nhsconnect/gpc-consumer-support/wiki/Build-user-interface)
* [Using search and filters](https://github.com/nhsconnect/gpc-consumer-support/wiki/Use-search-and-filters)
* [Understanding the medication prescribing and dispensing process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process)
* [Handling different types of medication, terminologies and devices](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handle-different-types-of-medication-and-device)