## How do I find out if a patient has been prescribed a certain medication? 

Any check for medication history should include discussion with the patient and reference to as many information sources as possible.
Whilst accessing the registered GP's full patient medication history via GP Connect is likely to provide the most complete source of medication details available, it may still be incomplete.

When viewing or applying data searches to a patient medication history to search for a particular medication, the consuming system should be aware of the naming conventions used for medications via GP Connect.
GP Connect may use any of the dm+d (the NHS standard drug dictionary - see the [dm+d description guidance](https://www.nhsbsa.nhs.uk/sites/default/files/2018-09/dm%2Bd%20description%20guidance%20v1.0.docx) for more detail) formats with SNOMED CT or other coding.
Currently, medications are most commonly in a VMP or AMP form, but other forms are possible.
Medications will occasionally be shared uncoded as text only. 
 
#### GP Connect FHIR&reg; elements

The medication or medical device is identified in the following element
- [medication.code](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medication.html#code)

The medication resource is only used to identify the medication item.
All other details of the medication are provided in the medicationStatement and medicationRequest resources which reference to the medication resource.

#### GP Connect test data examples

There are two items for aspirin with different coding and text
* VMP: Aspirin 300mg gastro-resistant tablets
* AMP: Nu-Seals 300 gastro-resistant tablets (Alliance Pharmaceuticals Ltd)

Other examples of AMP medication include
* Cocois ointment (RPH Pharmaceuticals AB)
* Priadel 200mg modified-release tablets (Essential Pharma M)

Text / transfer degraded medication
* Magic Tincture

#### Associated hazards

7, 11, 37, 42, 85

## How can I tell whether the medication has been issued/was last issued?

It may be important to understand when the patient last received a prescription for a medication or to view the history of prescription issues for a medication.
There may also be occasions where there is a medication prescription on a patient's record which has not been issued to the patient.

GP Connect offers a variety of means to see whether the medication has been issued, when it was last issued and gives details of each individual issue. 
Where the last issue date is present it indicates that the medication has been issued at least once. 
The last issue date will be absent when the medication has not been issued by the GP.
Consumers should note that medications recorded as 'prescribed by another organisation' will not include a last issued date but may have been issued and taken by the patient.
Care should also be taken with repeat dispense medication where the GP will issue the full course of medication and the last issue date therefore relates to the first issue / issue of the full course.

A repeat medication course includes a count of how many prescriptions have been issued for the course to date (for the current authorisation).
The absence of this count is another indicator that a medication may not have been issued to the patient.

GP Connect also includes all individual prescription issues by default. 
Sorting through these can also identify a last issue date for a medication but the consumer must also be aware that
- prescription issues are not included for medications 'prescribed by another organisation'
- prescription issues for repeat dispense are estimated, calculated from the initial issue 

#### GP Connect FHIR&reg; elements

The last issue date is extension in the medicationStatement
- [MedicationStatement.extension(lastIssueDate)](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationstatement.html)

The number of issues for a repeat medication course is an extension of the medicationRequest
- [MedicationRequest.extension(repeatInformation)](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationrequest.html#extensionrepeatinformationnumberofrepeatprescriptionsissued)

Each individual prescription issue is in a medicationRequest with intent = order
- [MedicationRequest.dispenseRequest.validityPeriod](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationrequest.html#dispenserequestvalidityperiod)

#### GP Connect test data examples

The following items are examples of unissued medications
- Lansoprazole 15mg orodispersible tablets
- Amoxicillin 500mg capsules

The following items are examples of issued repeat and repeat dispense medications, with multiple issue records
- Furosemide 40mg tablets
- Contour TS testing strips (Ascensia Diabetes Care UK Ltd)

#### Associated hazards

7, 11, 37, 42, 85

## How do I know if the medication was being managed by an organisation other than the GP practice?

Sometimes GPs need to record information about medication that was prescribed elsewhere, for example by a hospital or bought over the counter in a pharmacy. These types of records are highlighted in GP Connect using the prescribingAgency extension to the MedicationStatement resource. Depending on your use case it may be necessary to indicate the origin of these medications to the end-user of your system. 

Unissued medications/medical devices and medications/medical devices that have been prescribed elsewhere are different concepts but modelled in a similar manner. They will both have been added to the system by a clinician at the practice and will be represented by a MedicationStatement and a MedicationRequest with an intent of plan, but with no further resources. This reflects that no orders have been placed for these medications/medical devices by the GP practice. Medications/medical devices that were prescribed elsewhere will be flagged as such by populating the PrescribingAgency extension in the Medication Statement.

For the purpose of decision support interaction-checking, these medications need to be considered.

#### GP Connect FHIR&reg; elements

[MedicationStatement.extension[prescribingAgency]](https://gpc-structured-1-5-0.netlify.app/accessrecord_structured_development_medicationstatement.html#extensionprescribingagency)

#### GP Connect test data examples

Co-codamol 15mg/500mg tablets

#### Associated hazards

37, 38, 45, 86

## How do I know if the patient's dosage has changed over time?

Changes in medication dosage may be necessary as a result of monitoring a patient’s condition. 
The information of a change in the dosage may be key to understanding changes in test results or other aspects of a patient’s condition or the clinician may want to check that the medication has been changed in response to such circumstances. 

The latest prescription of the medication may not be the only one, so it may be necessary to trace back through a number of instances to see the full history.

GP Connect specifies that each prescription record should relate to a single dosage instruction. 
Where a provider cannot support this and a prescription has changed in dosage throughout the full course, then the provider must include a warning message and date the dosage last changed (although there could be more than one change). 
GP Connect includes all issues of a repeat medication by default so that the consumer can inspect all those issues for changes over time. 

GP Connect will link all prescription records from the provider with the same medication item (where that medication is identical across repeat courses) so they can easily be sorted and displayed if required. 
GP Connect may also include a reference to a prior prescription where there has been a re-authorisation enabling a chain of prescriptions to be traced back. However, where the form or the strength of the medication has changed then GP Connect will present them as separate plans.

#### GP Connect FHIR&reg; elements

Data items where dosage changes within a repeat course (no re-authorisation)
* Date of dosage change: [MedicationStatement.extension(dosageLastChanged)](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationstatement.html#extensiondosagelastchanged)
* Warning of dosage change: [MedicationStatement.dosage.text](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationstatement.html#dosagetext)

**NB** The equivalent dosage information in medicationRequest does not include the change warning

Differences may occur across resources instances for the following elements
* [MedicationRequest.dosageInstruction](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationrequest.html#dosageinstructiontext)
* [MedicationRequest.dispenseRequest](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationrequest.html#dispenserequestquantity)

Identification of a re-authorised prescription (for any reason not just dosage changes)
* Prior prescription: [MedicationRequest.priorPrescription](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationrequest.html#priorprescription)

#### GP Connect test data examples

The following medication record has a change of dosage information within a repeat course 
* Clarithromycin 250mg tablets

The following medication records have a change across repeat courses and include a prior prescription reference
* Omeprazole 20mg gastro-resistant capsules 

#### Associated hazards

## How do I know if the patient's medication item has changed over time?

The medication item may be changed for example changes in medication strength or changes between generic and trade. 
Being able to recognise these changes may be key to understanding how long a medication has been taken by the patient and how that medication has changed over time.

Generally, separate prescription for equivalent but different medication items will not be linked in any way in the message.
The medication item will be coded and the consumer could use that information to identify similar or equivalent medications.
In some cases, where the prescription has been directly changed from one medication to another such as a generic / trade switch, there may be a direct reference to the previous prescription thereby enabling the records to be linked.

#### GP Connect FHIR&reg; elements

The medication resource is referenced from the following elements from which the medication item code can be utilised
* [medicationStatement.medicationReference](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationstatement.html#medicationreference)
* [medicationRequest.medication](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationrequest.html#medication)

Identification of a linked prior prescription (for any reason not just generic / trade switch)
* Prior prescription: [MedicationRequest.priorPrescription](https://developer.nhs.uk/apis/gpconnect-1-5-0/accessrecord_structured_development_medicationrequest.html#priorprescription)

#### GP Connect test data examples

Linked records for a generic / trade switch
* Aspirin 300mg gastro-resistant tablets
* Nu-Seals 300 gastro-resistant tablets (Alliance Pharmaceuticals Ltd)

Separate (not linked) prescriptions for different strengths of the same medication
* Atorvastatin 20mg tablets
* Atorvastatin 30mg tablets

#### Associated hazards

## How do I know if the medication was dispensed/taken?

At present, there is no way to determine whether a medication has been dispensed or taken.  Once the medication has been prescribed by the GP, it is up to the patient to decide whether to get the medication and take it.  As there is no link between the dispensing system and the GP System, it is not possible to determine whether medication has been dispensed or taken.

## How are repeat-dispense medications represented?

A repeat dispensed medication is for when a patient is expected to be on a medication for a prolonged period and is unlikely to be changed. 
In these circumstances, the clinician will have pre-authorised a set of prescriptions which can be obtained from a pharmacy without further interaction with the GP practice.

When a medication or medical device is repeat-dispensed the patient will be able to pick up the item from the pharmacy without the need for each prescription to be issued by the GP practice. Apart from the practice not needing to issue each prescription, repeat-dispensing works in a similar manner to repeat prescriptions where the doctor is able to determine the number of issues or the time period before needing to visit the doctor again for the prescription to be re-authorised.

#### Overview of how GP Connect supports this

Both repeat prescriptions and repeat dispenses are represented in a similar manner to the acute prescriptions.

The difference is that there is now a one-to-many relationship where there can be one MedicationRequest with an intent of plan and it can relate to many MedicationRequest resources that have an intent of order. In this relationship, every time a repeat has been issued it will be represented by a separate MedicationRequest with an intent of order.

For repeat dispensed medication or medical device, some of the resources relating to individual issues may be post-dated if the effective period of the medication or medical device has not elapsed. However, for all MedicationRequest resources with an intent of order the authoredOn date SHOULD be the same as the related MedicationRequest with intent of plan.

#### GP Connect FHIR&reg; elements

extension[prescriptionType]

Data type: extension (CodeableConcept)	Optionality: Mandatory	Cardinality

#### GP Connect test data examples

* Cocois ointment (RPH Pharmaceuticals AB)
* Contour TS testing strips (Ascensia Diabetes Care UK Ltd)

#### Associated hazards

87

## How should I interpret information about repeat courses?

![Mock up of medical record](https://github.com/nhsconnect/gpc-consumer-support/blob/master/images/Meds_mockup.png)

The diagram above splits the different methods of prescribing repeat medication into repeat, repeat dispensed and discontinued repeat drugs. 

The example shows a summary of each course of the repeat drug without containing all the details about every issue. Splitting the types up will make it easier for clinicians to understand more easily what has been prescribed and dispensed. It also clearly displays when the medication was last issued so it is obvious when the patient was last given a prescription by their GP practice.

Depending on the use case, it may also be helpful for a clinician to see the details of the issues of each repeat drug. One way to display this may be to click through on a single medication to a list of all the issues which may be displayed using similar fields to the ‘Acute’ table above.

#### GP Connect FHIR&reg; elements

MedicationRequest.extension[prescriptionType]

#### GP Connect test data examples

There are numerous repeat medication items in the medications test data record and all should be used to ensure repeat and repeat dispenses are communicated appropriately.

#### Associated hazards

Hazards 55, 84, 85 and 87

## Quick links

**Test data files**

* [Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/AR%20Structured%20p1%20consumer%20test%20data%20v0.6.xlsx)
* [Hazard log](https://github.com/nhsconnect/gpc-consumer-support/raw/master/test_data_files/GP_Connect_Hazard_Log_Consumers_v0.8_DRAFT.xlsx)

**Test data help pages**

* [Home - Consumer test data](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-test-data)
* [Building a user interface](https://github.com/nhsconnect/gpc-consumer-support/wiki/Build-user-interface)
* [Using search and filters](https://github.com/nhsconnect/gpc-consumer-support/wiki/Use-search-and-filters)
* [Handling different types of medication, terminologies and devices](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handle-different-types-of-medication-and-device)
* [Handling stopped medications and allergies](https://github.com/nhsconnect/gpc-consumer-support/wiki/Handling-stopped-medications)