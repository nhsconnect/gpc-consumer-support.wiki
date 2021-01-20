# Demonstrator

GP Connect API is an FHIR® based API for communicating with GP IT systems.  To help you develop your consumer system GP Connect has a demonstrator for each capability. The Path to Live environments are listed below, evidence for each Stage Gate needs to be satisfied and approved before progressing onto the next environment. 

**Internet Facing - Gate 1**

https://orange.testlab.nhs.uk/

Is a basic environment which gives access to the consumer to the backend API’s. This environment allows the consumer application to access the API’s and ensure their UI can handle the response.  Around 70% of your SCAL evidence can be collected in the Internet Facing Demonstrator.

**Open Test - Gate Two** 

https://orange.testlab.nhs.uk/opentest.html
https://digital.nhs.uk/services/path-to-live-environments/opentest-environment

This environment is not always mandatory if the consumer already is PDS compliant and has existing LDAP/SDS capability then open test is not required. Access to this environment is only granted once your evidence from ‘Internet Facing Environment’ Gate One has been approved. This environment gives access to the backend API’s but also the SSP and PDS/SDS. This environment allows the consumer application to access the API’s and ensure their UI can handle the response, as well as access to LDAP /SSP to ensure they can achieve integration.  More SCAL evidence is collected in the open test environment. 

**Integration (INT) - Gate Three and Gate Four**

Access to this environment is only granted once the evidence from Internet Facing Environment Gate One and Open Test Environment Gate Two has been approved. You will need Endpoint Registration Process to grant access to INT. This is a fully working environment to allow End to End testing and validation of the requirements. The Integration Environment allows you to you to carry out complete endpoint registration for your product, does allow you to Interact with the Provider environments and it is also a reflect of what is in Live especially from a security perspective.
