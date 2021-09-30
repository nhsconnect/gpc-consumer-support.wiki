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

### Temporary links
These links are to help us while we redesign the Consumer Support Hub. They will eventually be deleted and replaced with links in the right-hand navigation.

* [Home (new)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Home-page)

* [Information governance (IG)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-governance-(IG)-(review-version))

* [Prerequisites](https://github.com/nhsconnect/gpc-consumer-support/wiki/GP-Connect-prerequisites-and-expressing-an-interest)

* [Assurance process overview – consumer assurance process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Assurance-Process-Overview-%E2%80%93-Consumer-Assurance-Process)

  * [Access Record: HTML and Appointment Management assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Access-Record:-HTML-and-Appointment-Management-assurance)

  * [Access Record: Structured assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Access-Record:-Structured-assurance)

  * [---- Gate 1](https://github.com/nhsconnect/gpc-consumer-support/wiki/Gate-1-%E2%80%93-Test-in-internet-facing-demonstrator)

  * [---- Gate 2](https://github.com/nhsconnect/gpc-consumer-support/wiki/Gate-2-%E2%80%93-Test-in-OpenTest-environment)

  * [---- Gate 3](https://github.com/nhsconnect/gpc-consumer-support/wiki/Gate-3-%E2%80%93-Test-in-Integration-(INT)-environment)

  * [---- Gate 4](https://github.com/nhsconnect/gpc-consumer-support/wiki/Gate-4-%E2%80%93-Test-in-Integration-(INT)-against-the-providers)

  * [---- Clinical assurance for Access Record: Structured](https://github.com/nhsconnect/gpc-consumer-support/wiki/Clinical-assurance-for-Access-Record:-Structured)

  * [Send Document assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-assurance)

  * [---- Send Document prerequisites](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-prerequisites)

  * [---- Send Document – Mesh and ITK3](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-%E2%80%93-Mesh-and-ITK3)

  * [---- Send Document – Gate 3](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-%E2%80%93-Gate-3)

  * [---- Send Document – Gate 4](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-%E2%80%93-Gate-4)

* [Going live](https://github.com/nhsconnect/gpc-consumer-support/wiki/Going-Live)

* [Contact us](https://github.com/nhsconnect/gpc-consumer-support/wiki/Contact-Us)

