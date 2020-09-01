## Clinical relevance

## Associated hazard

## Overview of how GP Connect supports this

## GP Connect data items

## GP Connect test data examples

## Related items

Sometimes GPs need to record information about medication that was prescribed elsewhere, for example by a hospital or bought over the counter in a pharmacy. These types of records are highlighted in GP Connect using the prescribingAgency extension to the MedicationStatement resource. Depending on your use case it may be necessary to indicate the origin of these medications to the end user of your system. 

Related data items
Co-codamol 15mg/500mg tablets [add a link to the spreadsheet]

Clinical example
<How to relate this to users?> e.g. you might indicate this to users using a column on a table

<Pete and Martin provided the following excerpts from the spec:>
Unissued medications/medical devices and medication/medical devices prescribed elsewhere
Unissued medications/medical devices and medications/medical devices that have been prescribed elsewhere are different concepts but modelled in a similar manner. They will both have been added to the system by a clinician at the practice and will be represented by a MedicationStatement and a MedicationRequest with an intent of plan, but with no further resources. This reflects that no orders have been placed for these medications/medical devices by the GP practice. Medications/medical devices that were prescribed elsewhere will be flagged as such by populating the PrescribingAgency extension in the Medication Statement.
extension[prescribingAgency]
Data type: CodeableConcept	Optionality: Mandatory	Cardinality: 1..1
This details the care setting in which the medication was prescribed. Currently this will only detail if the medication was prescribed by the GP practice or by another organisation, however in the future this valueset could be built on to be more specific about where a medication was prescribed. For instance, if the patient was prescribed a medication by a hospital or bought a medication over the counter then this would be indicated here.
For repeat and repeat dispensed medications the value identifies the care setting where the medication plan (rather than any specific issue in the plan) was authorised.
