# Demonstrator

GP Connect API is an FHIR® based API for communicating with GP IT systems.  To help you develop your consumer system GP Connect has a demonstrator for each capability. 

The Path to Live environments are listed below, evidence for each Stage Gate needs to be satisfied and approved before progressing onto the next environment. 

**Internet Facing - Gate One**

https://orange.testlab.nhs.uk/

Is a basic environment which gives access to the consumer to the backend API’s. This environment allows the consumer application to access the API’s and ensure their UI can handle the response.  Around 70% of your SCAL evidence can be collected in the Internet Facing Demonstrator.

**Open Test - Gate Two** 

https://orange.testlab.nhs.uk/opentest.html


This environment has spine core functionality and gives the consumer application access to LDAP, SSP, SDS and PDS functionality. This stage is only required if a consumer is not PDS compliant through their own integration to SMSP-PDS or via a third party. OpenTest is a closed environment accessible only via the VPN token supplied, with predefined endpoints and products. There is no requirement for registration, MPV, DNS registrations or IA Client installation to be completed

Access is requested by contacting Platform Support Desk, further information is found on the following webpage - 

https://digital.nhs.uk/services/path-to-live-environments/opentest-environment

**Integration (INT) - Gate Three and Gate Four**

Access to this environment is only granted once the evidence from Internet Facing Environment Gate One and Open Test Environment Gate Two has been approved. You will need Endpoint Registration Process to grant access to INT. This is a fully working environment to allow End to End testing and validation of the requirements. The Integration Environment allows you to you to carry out complete endpoint registration for your product, does allow you to Interact with the Provider environments and it is also a reflect of what is in Live especially from a security perspective.
