Draft

Assurance for Send Document (Consultation Summary, Online Consultation and Generic Send Document) follows a slightly different process than the other GP Connect products.

<img src="https://github.com/nhsconnect/gpc-consumer-support/blob/master/images/GP%20Connect%20Consumer%20Assurance%20process%20overview%20SEND%20DOCUMENT.png" alt="Consumer process overview for Access Record: HTML and Appointment Management" class="center"><br>

## Prerequisites

As well as the general [GP Connect prerequisites](https://github.com/nhsconnect/gpc-consumer-support/wiki/GP-Connect-prerequisites-and-expressing-an-interest), there are specific Send Document prerequisites, which vary depending on whether you are developing Consultation Summary, Online Consultation or Generic Send. Here's a summary:

| Requirement          | Consultation Summary                                                                   | Online Consultation                                                                                                               | Generic Send Document                                                                                                             |
|----------------------|----------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| HSCN connection      | Not required (implicitly available as clinical system will be using this consultation) | Not required as accessed via the internet                                                                                         | Not required as accessed via the internet                                                                                         |
| PDS compliance       | Not required (implicitly available as clinical system will be using this consultation) | Not required but consumers must be able to use a method that provides enough information for a patient to be successfully matched | Not required but consumers must be able to use a method that provides enough information for a patient to be successfully matched |
| Clinical safety      | Required                                                                               | Required                                                                                                                          | Required                                                                                                                          |
| IG                   | Required                                                                               | Required                                                                                                                          | Required                                                                                                                          |
| Connection Agreement | Required                                                                               | Required                                                                                                                          | Required                                                                                                                          |

## Mesh and ITK3

### Consumer guide to achieving technical conformance
This document sets out the different assurance requirements you will need to follow based on the GP Connect prerequisites (for example, PDS) that you may or may not have in place.

The intended audience for this document is the technical development team who would need details of the test tools, test environments, and the test routes for achieving technical conformance.

It's really important at this stage that you familiarise yourself with the [GP Connect Consumer Supplier Test Assurance for achieving Technical Conformance](https://github.com/nhsconnect/gpc-consumer-support/blob/master/GP%20Connect%20Consumer%20Supplier%20Test%20Pathways%20For%20Achieving%20Technical%20Conformance%20v2.2.pdf) guide and identify which test route to follow. 

### MESH API or MESH client  
Message Exchange for Social Care and Health (MESH) gives the ability to securely transfer files between social and health care organisations. For further information, visit [MESH](https://digital.nhs.uk/services/message-exchange-for-social-care-and-health-mesh). 

**Important:** The preferred method for sending online consultation reports is the MESH API. This is because the MESH API is more easily integrated into sending systems, and the MESH API Address Lookup function needs to be used to identify MESH mailbox IDs for community pharmacies. 

If using the MESH client then you will be unable to send a message back to a community pharmacy.

### ITK3 Compliance 
ITK3 Messaging Distribution is the term used for a set of generic FHIR messaging components. 

For an introduction to ITK3 and the specifications, see [Introduction to ITK3 Messaging Distribution](https://developer.nhs.uk/apis/itk3messagedistribution-2-9-0/). For further information on the requirements for compliance, contact itkconformance@nhs.net. 

Once ITK3 and either MESH API or MESH Client is in place, consumers can develop ]Send Document specifications](https://digital.nhs.uk/services/gp-connect/gp-connect-specifications-for-developers).

**Note:** Currently only the specification for Consultation Summary is available to develop against. Specifications for Online Consultation and Generic Send will be released in due course.

## Gate 3

**Gate 3 entry criteria:** 

* MESH API or MESH Client 
* ITK3 compliance 
* Must be able to meet the GP Connect prerequisites

You will then be required to get access to the INT environment and a MESH mailbox set up and configured for the Send Document workflow and the ITK3 Test Harness. This is all completed by Platforms Support and all setup information is included in the [GP Connect Consumer Supplier Test Assurance for achieving Technical Conformance](https://github.com/nhsconnect/gpc-consumer-support/blob/master/GP%20Connect%20Consumer%20Supplier%20Test%20Pathways%20For%20Achieving%20Technical%20Conformance%20v2.2.pdf) guide.

Once these are in place you will then be able to complete the SCAL and run the required tests to provide evidence to support your SCAL submission. 

Sign-off by NHS Digital subject matter experts (SMEs) will be required before progressing to Gate 4.

### Test scripts 
Refer to the link in [assurance overview](https://github.com/nhsconnect/gpc-consumer-support/wiki/Assurance-Process-Overview-%E2%80%93-Consumer-Assurance-Process) or the SCAL for the test scripts.

## Gate 4

**Gate 4 entry criteria:** 

* Successful completion of Gate 3 

The purpose of this gate is to be able to interact directly with the receivers of the document in an environment that will reflect the live environment. There is no test evidence required for this gate, but an email confirming that end-to-end testing has been successful will be required. 

### Technical conformance
When your SCAL has been approved, NHS Digital's Solutions Assurance team will create and issue a Technical Conformance Certificate which finalises the assurance process.

The Technical Conformance Certificate gives you the approval to deploy your consumer product into Live in conjunction with your end-user, once a connection agreement has been signed.

### Temporary links
These links are to help us while we redesign the Consumer Support Hub. They will eventually be deleted and replaced with links in the right-hand navigation.

* [Home (new)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Home-page)

* [Information governance (IG)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-governance-(IG)-(review-version))

* [Prerequisites](https://github.com/nhsconnect/gpc-consumer-support/wiki/GP-Connect-prerequisites-and-expressing-an-interest)

* [Assurance process overview – consumer assurance process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Assurance-Process-Overview-%E2%80%93-Consumer-Assurance-Process)

  * [Access Record: HTML and Appointment Management assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Access-Record:-HTML-and-Appointment-Management-assurance)

  * [Access Record: Structured assurance](https://digital.nhs.uk/developer/api-catalogue/gp-connect-access-record-structured-fhir) (external link to API Catalogue)

  * [Send Document assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-assurance)

* [Going live](https://github.com/nhsconnect/gpc-consumer-support/wiki/Going-Live)

* [Contact us](https://github.com/nhsconnect/gpc-consumer-support/wiki/Contact-Us)