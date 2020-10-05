## How should I process medications that are not SNOMED coded?

Some data that is returned by GP Connect may not be SNOMED coded. Details about the variations in coding and how to process them are available in the [Populating the codable concept](https://gpc-structured-1-5-0.netlify.app/pages/accessrecord_structured/GuidanceOnCodeableConcept.pdf) document. 

Data that is received may be coded in another terminology or coded as a degraded item that contains a textual representation of the medication. Other examples of alternative terminoligies to SNOMED are Read2 or multilex. A medication may not contain a code and only have the code.text field populated or may be populated with a record degrade code.

**Processing a code other than SNOMED**

Where an item has been coded in a GP system using a code other than SNOMED and there is no translation, then you will receive a coding element with a different system entry.

If the ‘system’ represents a terminology that the consuming system understands, then it can process the code.

If the consuming system does not understand the terminology, then it can use the relevant SNOMED degrade code. In this case, it would be:

    196421000000109    Transfer-degraded medication entry 

It **MUST** then take the display element from the example below and store that with the degrade code to the user:

![Display element](https://github.com/nhsconnect/gpc-consumer-support/blob/master/images/display_element.png)

If this information is then propagated on via export the consuming system **MUST** export it as a SNOMED degrade code with the code.text element containing the ‘display’, which is what the clinician that entered the data at the GP practice would have seen at the time. 

The above EMIS code would look like the example below if de-graded and then re-exported.

![Degrade example](https://github.com/nhsconnect/gpc-consumer-support/blob/master/images/DegradeExample.PNG)

**Processing a translation set**

In some cases, there may be more than one code in a codeable concept. In the example below, there is an EMIS drug code that has a SNOMED translation that will be part of dm+d:

![EMIS drug code](https://github.com/nhsconnect/gpc-consumer-support/blob/master/images/EMIS_drug_code.png)
 
When processing the above, a consuming system should process the SNOMED code. 

If the coding.display elements are not lexicaly identical then in order to preserve the originally input text this must be processed as follows,

 - Identify the originally entered coding element using the coding.userSelected element which is set to 'TRUE'
 - Select the coding.display element from this instance of coding
 - This string of text **MUST** be displayed to the user of the consumer application.  
 - If the data may be exported at a later time this text **MUST** be stored and exported in the code.text field. 

This preserves the text originally entered by the clinician at the GP practice.

**Processing a degrade**

Where a code has been exported using a degrade code the consuming system **MUST** display the 
string from the code.text field to the user so they are able to see what the clinician had originally recorded. If the data may be exported at a later time this **MUST** be stored and exported in the code.text field. This preserves the text originally entered by the clinician at the GP practice.

![Preserved_text](https://github.com/nhsconnect/gpc-consumer-support/blob/master/images/preserved_text.png)
 
#### GP Connect FHIR&reg; elements

[AllergyIntolerance.code](https://developer.nhs.uk/apis/gpconnect-1-2-2/accessrecord_structured_development_allergyintolerance.html#code)

[Medication.code](https://developer.nhs.uk/apis/gpconnect-1-2-2/accessrecord_structured_development_medication.html#code)

#### GP Connect test data items

* Loratadine 5mg/5ml oral solution / LORATADINE syrp 5mg/5ml (translation)
* Magic Tincture (degrade)

#### Related hazards

Hazard 2

## How are medical devices treated in GP Connect?

Medical devices are treated in the same way as any other medication in GP Connect. The vast majority will be dm+d coded and they can be any type of prescription acute, repeat, etc. They can be discontinued or unissued and behave identically to any other medication in GP Connect.

#### GP Connect FHIR&reg; elements

[Medication.code](https://developer.nhs.uk/apis/gpconnect-1-2-2/accessrecord_structured_development_medication.html#code)

#### GP Connect test data examples

* Adjustable ostomy belt NSI 23 25mm (A H Shaw and Partners Ltd)

#### Related hazards

## Quick links

**Test data files**

* [Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/AR%20Structured%20p1%20consumer%20test%20data%20v0.6.xlsx)
* [Hazard log](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/GP_Connect_Hazard_Log_Consumers_v0.8_DRAFT.xlsx)

**Test data help pages**

* [Home - Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-test-data)
* [Building a user interface](https://github.com/nhsconnect/gpc-consumer-support/wiki/Build-user-interface)
* [Using search and filters](https://github.com/nhsconnect/gpc-consumer-support/wiki/Use-search-and-filters)
* [Understanding the medication prescribing and dispensing process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Understand-the-medication-prescribing-and-dispensing-process)
* [Handling stopped medications and allergies](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handling-stopped-medications)
