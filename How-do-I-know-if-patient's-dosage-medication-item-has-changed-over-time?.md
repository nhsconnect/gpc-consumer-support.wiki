# Change of dosage

## Clinical relevance

Changes in medication dosage may be necessary as a result of monitoring a patient’s condition. 
The information of a change in the dosage may be key to understanding changes in test results or other aspects of a patient’s condition or the clinician may want to check that the medication has been changed in response to such circumstances. 
The latest prescription of the medication may not be the only one, so it may be necessary to trace back through a number of instances to see the full history.

## Associated hazard

## Overview of how GP Connect supports this

GP Connect specifies that each prescription record should relate to a single dosage instruction. 
Where a provider cannot support this and a prescription has changes in dosage throughout the full course, then the provider must include a warning message and date the dosage last changed (although there could be more than one change). 
GP Connect includes all issues of a repeat medication by default so that the consumer can inspect all those issues for changes over time. 
GP Connect will link all prescription records from the provider with the same medication item (where that medication is identical across repeat courses see also …) so they can easily be sorted and displayed if required. 
GP Connect may also include a reference to a prior prescription where there has been a re-authorisation enabling a chain of prescriptions to be traced back.

## GP Connect data items

Data items where dosage changes within a repeat course (no re-authorisation)
* Date of dosage change: MedicationStatement.extension(dosageLastChanged)
* Warning of dosage change: MedicationStatement.dosage.text
NB The equivalent dosage information in medicationRequest does not include the change warning

Differences may occur across resources instances for the following elements
* MedicationRequest.dosageInstruction
* MedicationRequest.dispenseRequest

Identification of a re-authorised prescription (for any reason not just dosage changes)
* Prior prescription: MedicationRequest.priorPrescription

## GP Connect test data examples

The following medication record has a change of dosage information within a repeat course 
* Clarithromycin 250mg tablets

The following medication records have a change across repeat courses and include a prior prescription reference
* Omeprazole 20mg gastro-resistant capsules 

## Related items

# Change of Medication Item

## Clinical relevance

The medication item may also be changed between generic and trade form. 
Being able to recognise these changes may be key to understanding how long a medication has been taken by the patient and how that medication has changed over time.

## Associated hazard

## Overview of how GP Connect supports this

## GP Connect data items

## GP Connect test data examples

## Related items
