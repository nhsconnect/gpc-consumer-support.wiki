The [GP Connect demonstrator](https://orange.testlab.nhs.uk/) test data is designed to reflect a variety of data statuses and permutation rather than to be clinically correct. The test data is intended to expose features of the FHIR&reg; resources to support technical and clinical testing of the consumer systems prior to and during assurance. Use this test data to clinically assure your product. 

The test data will evolve with changes in the specification or additional scenarios identified to support testing. It is not intended to cover every data permutation, but it does cover a wide variety of common and edge cases from all GP suppliers. Some scenarios may be specific to some providers, but not all.

As we progress through the structured record development, further content will be added, but for each clinical area represented by the structured record we will provide test data record(s); readable conversions of the test data; data descriptions and/or frequently asked questions.

A [Hazard log](https://github.com/nhsconnect/gpc-consumer-support/wiki/Clinical-Safety-Guidance-and-Hazard-Log#hazard-log) is available covering all clinical areas and identifies potential clinical hazards that could occur when using the GP Connect functionality through a consumer system and should support identifying clinical test scenarios.

* We've worked with consumers previously to help them understand the data they receive from the GP Connect API. This has enabled them to process the data and display it to their users in a clinically safe way (complying with clinical safety standards: [SCCI0160 and SCCI0129](https://developer.nhs.uk/apis/gpconnect-1-2-7/designprinciples_clinical_safety_principles.html)). We've answered some [frequently asked questions](https://github.com/nhsconnect/gpc-consumer-support/wiki/Frequently-asked-questions).

## Medications

* [Medication Test Patient 1](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/Consolidation_meds_test_record_v126.json) - this is a JSON mock-up of a medications response providing a relatively simple set of examples of medication records from GP systems created to support consumer clinical testing

* [Medication Test Patient 2](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/Consolidation_meds_test_record_secondary_v126.json) - an additional JSON mock-up with further examples, some of which are more complex scenarios

* [Clinical test data descriptions](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/AR%20Structured%20p1%20consumer%20test%20data%20v0.6.xlsx) - this spreadsheet contains medication data extracted from the JSON response in a more readily viewable format. Reference values are included in the hidden columns to make it easier to find the medication in the JSON file if required.

* [Medications Frequently Asked Questions](https://github.com/nhsconnect/gpc-consumer-support/wiki/Clinical-Test-Data-Medications-Guidance#Frequently-asked-questions) - through working with consumers implementing structured medications we have answered some common questions

## Allergies and Adverse Reactions

* [Allergies Test Patient](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/Consolidated_Allergies_Test_Record_v_1_2_6.json) - this is a JSON mock-up of an allergies response providing a variety of allergy and sensitivity records from GP systems created to support consumer clinical testing

* [Clinical test data descriptions](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/AR%20Structured%20p1%20consumer%20test%20data%20v0.6.xlsx) - this spreadsheet contains allergy data extracted from the JSON response in a more readily viewable format. Reference values are included in the hidden columns to make it easier to find the allergy or adverse reaction in the JSON file if required.
