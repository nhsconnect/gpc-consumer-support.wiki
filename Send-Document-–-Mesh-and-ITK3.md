Draft

## Consumer guide to achieving technical conformance
This document sets out the different assurance requirements you will need to follow based on the GP Connect prerequisites (for example, PDS) that you may or may not have in place.

The intended audience for this document is the technical development team who would need details of the test tools, test environments, and the test routes for achieving technical conformance.

It's really important at this stage that you familiarise yourself with the [GP Connect Consumer Supplier Test Assurance for achieving Technical Conformance](https://github.com/nhsconnect/gpc-consumer-support/blob/master/GP%20Connect%20Consumer%20Supplier%20Test%20Pathways%20For%20Achieving%20Technical%20Conformance%20v2.2.pdf) guide and identify which test route to follow. 

## MESH API or MESH client  
Message Exchange for Social Care and Health (MESH) gives the ability to securely transfer files between social and health care organisations. For further information, visit [MESH](https://digital.nhs.uk/services/message-exchange-for-social-care-and-health-mesh). 

**Important:** The preferred method for sending online consultation reports is the MESH API. This is because the MESH API is more easily integrated into sending systems, and the MESH API Address Lookup function needs to be used to identify MESH mailbox IDs for community pharmacies. 

If using the MESH client then you will be unable to send a message back to a community pharmacy.

## ITK3 Compliance 
ITK3 Messaging Distribution is the term used for a set of generic FHIR messaging components. 

For an introduction to ITK3 and the specifications, see [Introduction to ITK3 Messaging Distribution](https://developer.nhs.uk/apis/itk3messagedistribution-2-9-0/). For further information on the requirements for compliance, contact itkconformance@nhs.net. 

Once ITK3 and either MESH API or MESH Client is in place, consumers can develop ]Send Document specifications](https://digital.nhs.uk/services/gp-connect/gp-connect-specifications-for-developers).

**Note:** Currently only the specification for Consultation Summary is available to develop against. An Online Consultation specification will be released in due course.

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

