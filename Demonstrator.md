# Demonstrator

GP Connect API is an FHIR® based API for communicating with GP IT systems.  To help you develop your consumer system GP Connect has a demonstrator for each capability.

Please see the link below to each of the demonstrators:

https://orange.testlab.nhs.uk/ 

**Internet Facing Environment:- Gate One**

Is a basic environment which gives access to the consumer to the backend API’s. This environment allows the consumer application to access the API’s and ensure their UI can handle the response.  Around 70% of your SCAL evidence can be collected in the Internet Facing Demonstrator.

**Open Test Environment:- Gate Two** 

Access to this environment is only granted once your evidence from ‘Internet Facing Environment’ Gate One has been approved. This environment gives access to the backend API’s but also the SSP and PDS/SDS. This environment allows the consumer application to access the API’s and ensure their UI can handle the response, as well as access to LDAP /SSP to ensure they can achieve integration.  More SCAL evidence is collected in the Open Test Environment. 

**INT Environment:- Gate Three and Gate Four**

Access to this environment is only granted once the evidence from Internet Facing Environment Gate One and Open Test Environment Gate Two has been approved. You will need Endpoint Registration Process to grant access to INT. This is a fully working environment to allow End to End testing and validation of the requirements. The Integration Environment allows you to you to carry out complete endpoint registration for your product, does allow you to Interact with the Provider environments and it is also a reflect of what is in Live especially from a security perspective.
