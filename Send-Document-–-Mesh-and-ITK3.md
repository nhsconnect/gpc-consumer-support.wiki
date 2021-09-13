Draft

Consumer Guide to Achieving Technical Conformance
This document sets out the different assurance requirements you will need to follow based on the GP Connect pre-requisites (e.g. PDS) that you may or may not have in place.

The intended audience for this document is the technical development team who would need details of the test tools, test environments and the test routes for achieving technical conformance.


Its really important at this stage that you familiarise yourself with the Consumer Guide to Achieving Technical Conformance and identify which test route to follow. 



MESH API or MESH Client  
Message Exchange for Social Care and Health (MESH) gives the ability to securely transfer files between social and health care organisations. For further information please visit Message Exchange for Social Care and Health (MESH) - NHS Digital. 

Important: The preferred method for sending Online Consultation Reports is the MESH API, this is because the MESH API is more easily integrated into sending systems, and the MESH API Address Lookup function needs to used to identify MESH mailbox IDs for community pharmacies. 

If using the MESH Client then you will be unable to send a message back to a community pharmacy

ITK3 Compliance 
ITK3 Messaging Distribution is the term used for a set of generic FHIR messaging components. 

For an introduction to ITK3 and the specifications please see Introduction to ITK3 Messaging Distribution (developer.nhs.uk). For further information on the requirements for compliance, contact itkconformance@nhs.net. 

Once ITK3 and either MESH API or MESH Client is in place, consumers are to develop Send Document specifications GP Connect specifications for developers - NHS Digital.

Note: currently only the specification for Consultation Summary is available to develop against. Online Consultation specification will be released in due course.

### Temporary links
These links are to help us while we redesign the Consumer Support Hub. They will eventually be deleted and replaced with links in the right-hand navigation.

* [Home (new)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Home-page)

* [Information governance (IG)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-Governance-(IG))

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

