**Draft**

This area is designed to help, support and guide the GP Connect Consumer suppliers to achieve GP Connect technical conformance.

There is a maximum of four gates of testing that you will be required to complete to gain technical conformance. Evidence for each gate needs to be submitted and approved before consumers are able to progress to the next gate.

For Access Record Structured Consumers there will be some additional steps in the process to help us ensure that your system is clinically safe:

There will be the requirement to provide demonstrations of your system at various points in the process.
There will be the requirement to submit a Clinical Safety Case, Hazard Log and Clinical Risk Management Plan in draft before Gate 3,which will be reviewed by the GP Connect clinicians. 
Note that this assurance process is not applicable to the Send Document Product. Please see separate page for that information. 



The diagram below provides an overview of the Consumer Assurance Process  







Prior to starting Gate 1 of the Consumer Assurance Process it is essential that you take note of the following artefacts-


Consumer Onboarding Guide
This document describes the different Paths to Live consumer suppliers need to follow based on the GP Connect pre-requisites that may or may not already be in place.

The intended audience for this document is the technical development team who would need details of the test tools, test environments and the test routes for achieving technical conformance.


Its really important at this stage that you familiarise yourself with this document and identify which test route to follow. 

Consumer Onboarding Guide



GP Connect API specifications 
It is important to develop your product in accordance with the relevant GP Connect product specification. Supporting materials are available with our specifications.
As our Products evolve, our specifications may change to reflect this. Please ensure that you're always developing to the latest specification as not doing so may affect the ability to achieve technical conformance 

GP Connect specifications for developers - NHS Digital 





Testing Environments
GP Connect API is an FHIR® based API for communicating with GP IT systems. To help you develop your consumer system GP Connect has a demonstrator for each capability. There are a maximum of four testing environments that consumers will need to test in to achieve technical conformance. Each Gate of the process has a different environment to test different requirements. Further information is included under each Gate.





Clinical Safety Guidance and Hazard Log 
Clinical Safety Guidance
These documents provide guidance questions for Clinical Safety Officers to use when assuring GP Connect consumer systems into their own organisations.

Guide for Access Record HTML and Appointments
Guide for Access Record Structured
Clinical Safety Principles
Find out who is responsible for the clinical safety of GP Connect specifications and consumer systems.

Clinical Safety Principles
Hazard Log
This hazard log identifies potential clinical hazards that could occur when using the GP Connect functionality through a consumer system. Consumers should consider whether any of the hazards could apply to their system and the way users are going to use the system. If necessary, the consumer should take mitigating action to ensure the consumer is safe.

Hazard log 


CLINICAL RISK MANAGEMENT PLAN?

New clinical Guidance Toolkit - in development?? 


Clinical safety review of the consumer supplier system 
As part of accepting the consumer supplier system, the consumer organisation must comply with Clinical risk management standard DCB0160 and assess the system's clinical safety.  As part of the obligation to comply with DCB0160 the consumer organisation should appoint a Clinical Safety Officer who must:

review the consumer's suppliers clinical safety case report and hazard log and have accepted and mitigated any relevant clinical risks
establish their own clinical safety case report and hazard log in readiness for the implementation of GP Connect, making sure any relevant clinical risks and mitigation's passed from the supplier have been included 
Read more information on the clinical risk management standards.





Consumer Topologies
As you develop your consumer supplier system it is important to consider how your consumer system will interact with GP Connect.
The link below contains important information on consumer topologies and explains which organisations need ASIDS and Party Keys. Please review this information before you develop your product.

https://developer.nhs.uk/apis/gpconnect-0-7-3/integration_system_topologies.html

Please Note

GP Connect consumer supplier systems must have a unique ASID per organisation using the consumer system. Where GP Connect consumer applications are hosted or provisioned by another organisation, the ASID sent in the Ssp-From header, and the requesting_organization resource sent in the JWT must reflect the organisation from where the request originated, rather than the hosting organisation.





System Authentication Guidance
GP Connect doesn't mandate the use of smartcards, although these can be used if required.
However, GP Connect does require suppliers to implement local Role Based Access Control (RBAC) to ensure that only appropriate individuals are able to access patient information.

The documents linked below give further information on this requirement.

GP Systems Interface Mechanism Requirements V1

IG Requirements V4





DPIA - Data Protection Impact Assessment
This Data Protection Impact Assessment (DPIA) has been undertaken during the development of the GP Connect service to enable NHS Digital to systematically identify and minimise the privacy and data protection risks of the introduction of this new service. Organisations who use GP Connect and consumers who have developed a system that incorporates GP Connect capabilities should use this document to understand NHS Digital’s and their responsibilities as a Controller or Processor as part of GP Connect.

DPIA





SCAL - Supplier Conformance Assessment List
The SCAL is the document which contains all of the functional and non-functional requirements that need to be met in order to achieve technical conformance.  The SCAL is used to onboard to many NHS Digital products, so you may already have a working SCAL from another integration.

The SCAL is used throughout the whole of the assurance process and certain requirements need to be met at certain Gates. This is identified in the SCAL.

Against each requirement in the SCAL we will expect an explanation of compliance or submission of supporting evidence. For evidence, consumers will be expected to run the relevant test script which will enable them to demonstrate this. Evidence should be submitted in the form of screenshots and/or requests and responses. The SCAL and evidence will be subject to review and sign off by Solutions Assurance and any relevant SMEs before you can progress to the next Gate. 

The SCAL is subject to a 5 working day review SLA, however this may increase if we're experiencing a large number of SCALs being submitted. It is important to complete the document correctly and with as much detail as you can, as this will help reduce the number of reviews required for each Gate. 

A copy of the SCAL and further guidance on how to complete it will be provided by a member of the Assurance Team. 








***
This site is structured under the main page headers listed below. Click on each header to see more information:

* [Home Page](https://github.com/nhsconnect/gpc-consumer-support/wiki/Home-Page)

* [Information Governance (IG)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-Governance-(IG)-Draft)

* [GP Connect Prerequisites and expressing an interest](https://github.com/nhsconnect/gpc-consumer-support/wiki/GP-Connect-Prerequisites-and-expressing-an-interest)

* [Going Live](https://github.com/nhsconnect/gpc-consumer-support/wiki/Going-Live)

* [Contact Us](https://github.com/nhsconnect/gpc-consumer-support/wiki/Contact-Us)

* [FAQ](https://github.com/nhsconnect/gpc-consumer-support/wiki/Frequently-Asked-Questions)