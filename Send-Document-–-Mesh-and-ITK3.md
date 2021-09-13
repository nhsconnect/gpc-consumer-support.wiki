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