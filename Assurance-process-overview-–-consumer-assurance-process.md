**Draft**

For each of the GP Connect products, there is an assurance approach tailored to ensure that the APIs are safe for use by NHS healthcare staff. Click on the links below to find the assurance approach for the products you are developing.

  * [Access Record: HTML and Appointment Management assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Access-Record:-HTML-and-Appointment-Management-assurance)

  * [Access Record: Structured assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Access-Record:-Structured-assurance)

  * [Send Document assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-assurance)

Prior to starting any of the assurance processes or development of the products, it is essential that you read and understand the following information.

## GP Connect Application Programming Interfaces (API) specifications 
It is important to develop your product in accordance with the relevant GP Connect product specification. Supporting materials are available with our specifications.

As our products evolve, our specifications may change to reflect this. Please ensure that you're always developing to the latest [GP Connect specifications](https://digital.nhs.uk/services/gp-connect/gp-connect-specifications-for-developers) as not doing so may affect the ability to achieve technical conformance.

## System authentication guidance

GP Connect doesn't mandate the use of smartcards, although these can be used if required.

However, GP Connect does require suppliers to implement local role-based access control (RBAC) to ensure that only appropriate individuals are able to access patient information.

The documents below give further information on this requirement:

* [GP Systems Interface Mechanism Requirements V1](https://github.com/nhsconnect/gpc-consumer-support/blob/master/HSCIC-FNT-TO-TAR-0110.01%20GP%20Systems%20Interface%20Mechanism%20Requirements%20V1%20-%200.10.docx)

* [IG Requirements V4](https://github.com/nhsconnect/gpc-consumer-support/blob/master/HSCIC-FNT-TO-TAR-0113%2001%20IG%20Requirements%20V4%20-%200%2092%20(1).docx) 

## Consumer Supplier Test Assurance for achieving Technical Conformance
This document sets out the different assurance requirements you will need to follow based on the GP Connect prerequisites (for example, PDS) that you may or may not have in place.

The intended audience for this document is the technical development team who would need details of the test tools, test environments, and the test routes for achieving technical conformance.

It's really important at this stage that you familiarise yourself with the [Consumer Supplier Test Assurance for achieving Technical Conformance](https://github.com/nhsconnect/gpc-consumer-support/blob/master/GP%20Connect%20Onboarding%20Consumer%20Supplier%20Assurance%20for%20Technical%20Conformance%20v2.1.pdf) and identify which test route to follow. 

## Path to Live environments
GP Connect API is an FHIR® based API for communicating with GP IT systems. To help you develop your consumer system, GP Connect has a demonstrator for each capability. There is a maximum of four testing environments that consumers will need to test in to achieve technical conformance. Each gate of the process has a different environment to test different requirements. Further information is included under each gate.

For further information, please see [Path to Live environments](https://digital.nhs.uk/services/path-to-live-environments/).

## Consumer topologies
As you develop your consumer supplier system it is important to consider how your consumer system will interact with GP Connect.
The specification pages below contain important information on consumer topologies and explain which organisations need ASIDS and party keys. Please review this information before you develop your product.

* [Access Record: HTML – System topologies](https://developer.nhs.uk/apis/gpconnect-0-7-3/integration_system_topologies.html) 

* [Appointment Management – System topologies](https://developer.nhs.uk/apis/gpconnect-1-2-4/integration_system_topologies.html)

* [Access Record: Structured – System topologies](https://gpc-structured-1-5-0.netlify.app/integration_system_topologies.html) 

> **Note:** GP Connect consumer supplier systems must have a unique ASID per organisation using the consumer system. Where GP Connect consumer applications are hosted or provisioned by another organisation, the ASID sent in the Ssp-From header and the requesting_organization resource sent in the JWT must reflect the organisation from where the request originated, rather than the hosting organisation.

## Supplier Conformance Assessment List (SCAL)
 
The SCAL is the document that contains all of the functional and non-functional requirements that need to be met in order to achieve technical conformance. The SCAL is used to onboard many NHS Digital products, so you may already have a working SCAL from another integration.

The SCAL is used throughout the whole of the assurance process and certain requirements need to be met at certain Gates. This is identified in the SCAL.

Against each requirement in the SCAL, we will expect an explanation of compliance or submission of supporting evidence. For evidence, consumers will be expected to run the relevant test script which will enable them to demonstrate this. Evidence should be submitted in the form of screenshots and/or requests and responses. The SCAL and evidence will be subject to review and sign-off by Solutions Assurance and any relevant subject matter experts (SMEs) before you can progress to the next Gate. 

The SCAL is subject to a 10 working day review SLA. However, this may increase if we're experiencing a large number of SCALs being submitted. It is important to complete the document correctly and with as much detail as you can, as this will help reduce the number of reviews required for each Gate. 

A copy of the SCAL and further guidance on how to complete it will be provided by a member of the GP Connect Assurance Team. 

## Interoperability test data

### Demonstrator test data

* [GP Connect demonstrator test data](https://orange.testlab.nhs.uk/demonstrator-test-data.html)

### Test scripts

For the SCAL requirements, there is an associated test patient and test script accompanied with a test ID which then can be referenced from the test scripts below:

* [Access Record: HTML](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-Test-Scripts-HTML)

* [Appointment Management](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-Test-Scripts-Appointments) 

* [Access Record: Structured (Medications and Allergies)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-Test-Scripts-Structured)

* [Access Record: Structured (Full Record)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-Test-Scripts-Access-Record-Structured-(extended))

* [Send Document (Online Consultation and Consultation Summary)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-Test-Scripts-for-Send-Document-and-ITK-Test-Harness)

* [Spine Integration](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-Test-Scripts-Spine-Integration)

* [Foundations](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-Test-Scripts-Foundations)

* [Access Record: Access Document](https://github.com/nhsconnect/gpc-consumer-support/wiki/Consumer-Test-Scripts-Access-Document)

### Clinical safety review of the consumer supplier system

As part of accepting the consumer supplier system, the consumer organisation must comply with clinical risk management standards [DCB0129](https://digital.nhs.uk/data-and-information/information-standards/information-standards-and-data-collections-including-extractions/publications-and-notifications/standards-and-collections/dcb0129-clinical-risk-management-its-application-in-the-manufacture-of-health-it-systems) and [DCB0160](https://digital.nhs.uk/data-and-information/information-standards/information-standards-and-data-collections-including-extractions/publications-and-notifications/standards-and-collections/dcb0160-clinical-risk-management-its-application-in-the-deployment-and-use-of-health-it-systems), and assess the system's clinical safety. As part of the obligation to comply with DCB0129 and DCB0160, the consumer organisation should appoint a clinical safety officer (CSO) who must:

* review the consumer supplier's clinical safety case report and hazard log and have accepted and mitigated any relevant clinical risks
* establish their own clinical safety case report and hazard log in readiness for the implementation of GP Connect, making sure any relevant clinical risks and mitigations passed from the supplier have been included 

Read more information on the [clinical risk management standards](https://digital.nhs.uk/services/clinical-safety/clinical-risk-management-standards).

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



