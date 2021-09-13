Draft

Due to the nature of the information being consumed via the Access Record: Structured API, it is necessary for NHS Digital to ensure the information is being presented in a clinically safe way to the end-user in parallel with assuring technical compliance with the API specification.

The clinical testing is focused on the payload of the message and how to safely display or process the structured clinical data that is contained in it.

The technical testing is about how to move the data from A to B and all of the interactions, security, resilience, and so on, that are required to make that happen.

## Clinical testing
The objective of the clinical testing is to ensure clinically safe semantic interoperability of information that is exported from GP systems and then processed or displayed in a consuming system. In order for this to be the case, it is important that all the relevant information for a use case is available for processing/displaying in a way that preserves the original meaning.

To enable consuming systems to test that their system is clinically safe for each clinical area available via Access Record: Structured, we have created the following resources:

* a patient record, or for some more complex areas 2 records, that can be requested from the GP Connect demonstrator
* a description of each of the data items, what it is intending to test, and the hazards that it is intended to mitigate
* notes and guidance about each clinical area that describe how to process and display the data in a clinically safe way

These records have been designed to reflect the full range of data that can be exported from all of the existing provider systems. This represents the breadth of possible data that might be received by a consuming system via Access Record: Structured. This data has been designed to mitigate the hazards that we have identified in the GP Connect consumer hazard log.