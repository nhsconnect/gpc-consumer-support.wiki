# Frequently Asked Questions

The clinical importance of allergy and intolerance information coupled with the variability of implementations across GP systems means that there is a need for clear guidance on the utilisation of the GP Connect AllergyIntolerance resource.

We have prepared a set of test records for allergies and adverse reactions to represent a wide variety of examples of how the FHIR&reg; resource may be populated. 

This page is intended to be a live document to support clinical assurance of allergies and adverse reactions in consuming systems and will be updated as new data is available or new scenarios are identified. 
We welcome feedback to improve the scope and detail of this information and may add further items as appropriate.

**_ADD MENU_**

## Understanding the allergy and adverse reaction records

The GP Systems do not have a consistent way to record allergies. 
Details are provided in the GP Connect specification [Allergies guidance page](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergies_guidance.html).

Some of the differences described in the specification guidance are highlighted below with associated test records to demonstrate these differences.

### How are the allergy records coded?

The coding of the allergy is not limited to causative agents from the NHS dictionary of medicines and devices and its SNOMED CT equivalent codes.
Other SNOMED CT concepts which represent an allergy will be present in the code element.
The allergy may also have been originally captured using a terminology other than SNOMED, in which case the original code and terminology along with the SNOMED CT translation should be provided.
Where the original term text differs to the current preferred term, the text element will carry the original term and the consumer is expected to present this term to its users inline with our general terminology guidance.

Allergy records could also be degraded in the source system, in which case the term text will be provided against a degrade code of 196461000000101.

#### GP Connect FHIR&reg; elements

[allergyIntolerance.code](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#code)

#### GP Connect test data examples

* Drug allergy as a product - Faverin 50mg tablets (Mylan)
* Drug allergy as disorder - Adverse reaction to erythromycin
* Drug allergy as finding - Penicillin allergy 
* Degraded drug allergy - Sensitivity to Multilex action group: Antibacterials (in eye preparations)

#### Associated hazards

[Back to top](#frequently-asked-questions)

### How should I interpret the dates for the allergies?

The allergies resource supports three date elements but the GP systems do not support all these dates. 
The asserted date is a mandatory element and represents the date the patient's allergy was first know by the GP.
This could differ to the date it is recorded, but if the date the allergy became known about is not explicitly captured then the GP system will return the date recorded.

The onset date is intended to carry the date of the first manifestation of the allergy.
This could pre-date the asserted date and the consuming system should consider whether this, if available, would provide additional clinical meaning to the consumer.

The last occurrence date is to carry the most recent allergic reaction.
This is not currently populated but the systems which have completed assurance.

Consuming systems should be able to handle partial dates for any of these date elements.

#### GP Connect FHIR&reg; elements

* [allergyIntolerance.assertedDate](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#asserteddate)
* [allergyIntolerance.onset](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#onsetdatetime)
* [AllergyIntolerance.lastOccurrence](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#lastoccurrence)

#### GP Connect test data examples

* Partial date format (month/year) - Latex Allergy
* Onset and asserted dates differ - Atenolol 50mg tablets

#### Associated hazards

[Back to top](#frequently-asked-questions)

### How can I understand the severity, certainty or manifestation of an allergy or adverse reaction?

The severity and manifestation of an allergy or adverse reaction may be useful clinical information, but this is not routinely recorded in GP systems and therefore cannot be relied upon in data receive via GP Connect. 
Systems that support capturing this information in a structured format may populate the reaction and criticality elements.
Additional clinically relevant qualifiers for an allergy which are not supported by a specific FHIR element in the GP Connect allergyIntolerance profile will be populated to the note element.

#### GP Connect FHIR&reg; elements

* [AllergyIntolerance.criticality](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#criticality)
* [AllergyIntolerance.reaction](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#reactionmanifestation)
* [AllergyIntolerance.note](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#note)

#### GP Connect test data examples

* Record has certainty and severity - Paracetamol 500mg capsules
* No additional detail - Penicillin allergy

#### Associated hazards

[Back to top](#Frequently-asked-questions)

### Can I see how the allergy or adverse reaction was identified?

#### GP Connect FHIR&reg; elements

#### GP Connect test data examples

#### Associated hazards

[Back to top](#Frequently-asked-questions)

### I didn't receive any allergy records so can I take it the patient has no allergies?

The absence of allergy records returned by GP Connect should not be taken as an assertion the patient has no known allergies.
GP Connect supports the SNOMED CT concept for no known allergies.
Where this has been recorded to the patient record as a positive assertion of no known allergies, then it will be returned as a coded and dated resource entry.
Where an empty list or 'no known allergies' record is returned, the consumer system should consider how this relates to its use case and how to handle this information.

#### GP Connect FHIR&reg; elements

Applicable elements for a no known allergies assertion.
* [allergyIntolerance.code](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#code)
* [allergyIntolerance.assertedDate](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#asserteddate)

#### GP Connect test data examples

Alternative test patient records must be requested to receive messages for no allergy records or no known allergies.

* No allergy records - Patient ---------
* No known allergies - Patient ---------

#### Associated hazards

[Back to top](#Frequently-asked-questions)

## Building a user interface

### Which fields do I need to display to my users?

**_IMAGE_**

The fields you need to display to your users will depend on the use case that your product has been built for. 
Ultimately it should be the clinicians / users of the application who dictate what it is they need.
The design provided here is intended to represent fields of data we believe will most commonly be required.

When working with your users to build your application some things to consider are:

* how can you make the information concise and easy to navigate?
* what are the key things your users need to know?
* do you need to provide any onscreen guidance to explain the information being conveyed?
* will the application have different use cases that need different views of the data?

The better you understand how the application will be used, the more appropriate your design can be.

#### GP Connect FHIR&reg; elements

The information presented in the example design uses the following FHIR elements, but any element may be applicable to a given use case
* **_FHIR elements_**

#### GP Connect test data examples

All the allergy and adverse reactions in the test record should be used to evaluate your user interface. 
The information below may provide details of specific use cases and related allergy or adverse reaction records, but you should utilise all the records to prove your user interface.

#### Associated hazards

[Back to top](#Frequently-asked-questions)

### Should I separate drug and environmental allergies?

As with all design choices, this should be a decision for your clinician users and based around your clinical use case.
Some use cases may see potential benefit in focussing more on one category of allergy / adverse reaction to the other or simply to display them in separate groups.
In considering this, you should be aware of the way the [allergy category definition](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#category) for use in GP Connect.
There are circumstances where a non-drug allergy is given a medication category and where an adverse reaction to a drug may be given an environmental category.
Should the consuming system utilise the categorisation, then it must consider how it handles such data permutations.

#### GP Connect FHIR&reg; elements

[allergyIntolerance.category](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#category)

#### GP Connect test data examples

* Environment - Aspirin-induced angio-oedema-urticaria
* Medication - Cat allergy

#### Associated hazards

[Back to top](#Frequently-asked-questions)

## Using search and filters?

### Should I request / display resolved allergies?

GP Connect makes available resolved allergies.
The concept of a resolved allergy is not supported by all systems.
There is no requirement from GP Connect to request or to display resolved allergies provided their exclusion is clinically safe for the given use case.

#### GP Connect FHIR&reg; elements

A resolved allergy is identified by the GP Connect List resources (separate lists for active and resolved allergies) and by the [AllergyIntolerance.clinicalStatus](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#clinicalstatus) of 'resolved' on individual resources.

All elements are applicable for resolved allergies, but the following elements are specific to them
* [allergyIntolerance.extension(allergyEnd.endDate)](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#extensionallergyendenddate)
* [allergyIntolerance.extension(allergyEnd.endReason)](https://developer.nhs.uk/apis/gpconnect-1-6-0/accessrecord_structured_development_allergyintolerance.html#extensionallergyendendreason)

#### GP Connect test data examples

* DIAZEPAM
* Sensitivity to Multilex action group: Antimotility drugs

#### Associated hazards

[Back to top](#Frequently-asked-questions)

## Processing allergies and adverse reactions

### Can the allergy and adverse reaction records be used with decision support tools?

User research identified the use of structured data to facilitate decision support tools as one of its key potential benefits.
The use of structured allergy records in conjunction with decision support tools must bear in mind the [allergy coding applied in GP Systems](#how-are-the-allergy-records-coded) and the clinically safety risks associated with this.
Any consuming systems using the allergy information for decision support must ensure there is appropriate clinical oversight of the design and testing of the system.
The consumer must ensure that manual processes are in place to check the data used in decision support for an appropriate period of time to prove the system before any end to end automation may be considered for clinical assurance.

#### GP Connect FHIR&reg; elements

#### GP Connect test data examples

#### Associated hazards

[Back to top](#Frequently-asked-questions)

