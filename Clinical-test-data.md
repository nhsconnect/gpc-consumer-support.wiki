The [GP Connect demonstrator](https://orange.testlab.nhs.uk/) test data is designed to reflect a variety of data statuses and permutation rather than to be clinically correct. The test data is intended to expose features of the FHIR&reg; resources to support technical and clinical testing of the consumer systems prior to and during assurance. Use this test data to clinically assure your product. 

The test data will evolve with changes in the specification or additional scenarios identified to support testing. It is not intended to cover every data permutation, but it does cover a wide variety of common and edge cases from all GP suppliers. Some scenarios may be specific to some providers, but not all.

# Supporting materials

* [Medication Test Patient 1](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/Consolidation_meds_test_record_v126.json) - this is a JSON mock up of a medications response providing a relative simple set of examples of medication records from GP systems created to support consumer clinical testing

* [Medication Test Patient 2](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/Consolidation_meds_test_record_secondary_v126.json) - an additional JSON mock up with further examples some of which are more complex scenarios

* [Allergies Test Patient](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/Consolidated_Allergies_Test_Record_v_1_2_6.json) - this is a JSON mock up of an allergies response providing a variety of allergy and sensitivity records from GP systems created to support consumer clinical testing

* [Consumer test data descriptions](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/AR%20Structured%20p1%20consumer%20test%20data%20v0.6.xlsx) - this spreadsheet contains medication data extracted from the JSON response in a more readily viewable format. Reference values are included in the hidden columns to make it easier to find the medication in the JSON file if required.

* [Hazard log](https://github.com/nhsconnect/gpc-consumer-support/wiki/Clinical-Safety-Guidance-and-Hazard-Log#hazard-log) - identifies potential clinical hazards that could occur when using the GP Connect functionality through a consumer system. 

# Frequently asked questions
We've worked with consumers previously to help them understand the data they receive from the GP Connect API. This has enabled them to process the data and display it to their users in a clinically safe way (complying with clinical safety standards: [SCCI0160 and SCCI0129](https://developer.nhs.uk/apis/gpconnect-1-2-7/designprinciples_clinical_safety_principles.html)). 

We've answered some common questions in the pages below.

**Notes:** 

* These pages contain examples of how the data _may_ be presented. Hopefully, you'll find them useful, but bear in mind they are only suggestions - the way your users need to see the data may be different from that shown here.
* Both the consumer test data spreadsheet and hazard log are referred to in these pages.

## [Building a user interface](https://github.com/nhsconnect/gpc-consumer-support/wiki/Build-user-interface)

* [Which fields do I need to display to my users?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Build-user-interface#which-fields-do-i-need-to-display-to-my-users)
* [If I need to display the prescription type what types are there?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Build-user-interface#if-i-need-to-display-the-prescription-type-what-types-are-there)

## [Using search and filters](https://github.com/nhsconnect/gpc-consumer-support/wiki/Use-search-and-filters)

* [How does the date filter work?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Use-search-and-filters#how-does-the-date-filter-work)
* [How do I know what the patient's current meds are?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Use-search-and-filters#how-do-i-know-what-the-patients-current-meds-are)

## [Understanding the medication prescribing and dispensing process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process)

* [How do I find out if a patient has been prescribed a certain medication?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process#how-do-i-find-out-if-a-patient-has-been-prescribed-a-certain-medication)
* [How can I tell whether the medication has been issued/was last issued?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process#how-can-i-tell-whether-the-medication-has-been-issuedwas-last-issued)
* [How do I know if the medication was being managed by an organisation other than the GP practice?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process#how-do-i-know-if-the-medication-was-being-managed-by-an-organisation-other-than-the-gp-practice)
* [How do I know if the patient's dosage has changed over time?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process#how-do-i-know-if-the-patients-dosage-has-changed-over-time)
* [How do I know if the patient's medication item has changed over time?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process#how-do-i-know-if-the-patients-medication-item-has-changed-over-time)
* [How do I know if the medication was dispensed/taken?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process#how-do-i-know-if-the-medication-was-dispensedtaken)
* [How are repeat-dispense medications represented?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process#how-are-repeat-dispense-medications-represented)
* [How should I interpret information about repeat courses?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process#how-should-i-interpret-information-about-repeat-courses)

## [Handling different types of medication, terminology, and device](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handle-different-types-of-medication,-terminology,-and-device)

* [How should I process medications that are not SNOMED coded?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handle-different-types-of-medication,-terminology,-and-device#how-should-i-process-medications-that-are-not-snomed-coded)
* [How are medical devices treated in GP Connect?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handle-different-types-of-medication,-terminology,-and-device#how-are-medical-devices-treated-in-gp-connect)

## [Handling stopped medications and allergies](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handling-stopped-medications)

* [How should I handle stopped (actively discontinued) medication?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handling-stopped-medications#how-should-i-handle-stopped-actively-discontinued-medication)
* [How do I know if the patient is allergic to the medication?](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handling-stopped-medications#how-do-i-know-if-the-patient-is-allergic-to-the-medication)

