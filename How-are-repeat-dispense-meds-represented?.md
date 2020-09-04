## Clinical relevance
When a medication or medical device is repeat-dispensed the patient will be able to pick up the item from the pharmacy without the need for each prescription to be issued by the GP practice. Apart from the practice not needing to issue each prescription, repeat-dispensing works in a similar manner to repeat prescriptions where the doctor is able to determine the number of issues or the time period before needing to visit the doctor again for the prescription to be re-authorised.

## Associated hazard

## Overview of how GP Connect supports this
Both repeat prescriptions and repeat dispenses are represented in a similar manner to the acute prescriptions.

The difference is that there is now a one-to-many relationship where there can be one MedicationRequest with an intent of plan and it can relate to many MedicationRequest resources that have an intent of order. In this relationship, every time a repeat has been issued it will be represented by a separate MedicationRequest with an intent of order.

For repeat dispensed medication or medical device, some of the resources relating to individual issues may be post-dated if the effective period of the medication or medical device has not elapsed. However, for all MedicationRequest resources with an intent of order the authoredOn date SHOULD be the same as the related MedicationRequest with intent of plan.

## GP Connect data items
extension[prescriptionType]

Data type: extension (CodeableConcept)	Optionality: Mandatory	Cardinality: 0..1

## GP Connect test data examples
            {
            "url": "https://fhir.nhs.uk/STU3/StructureDefinition/Extension-CareConnect-GPC-PrescriptionType-1",
            "valueCodeableConcept": {
              "coding": [
                {
                  "code": "repeat",
                  "display": "Repeat",
                  "system": "https://fhir.nhs.uk/STU3/CodeSystem/CareConnect-PrescriptionType-1"
                }
              ]
            }
          }



## Related items