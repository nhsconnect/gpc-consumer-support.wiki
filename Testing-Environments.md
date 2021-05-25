# Testing Environments

GP Connect API is an FHIR® based API for communicating with GP IT systems.  To help you develop your consumer system GP Connect has a demonstrator for each capability. 

The Path to Live environments are listed below, evidence for each Stage Gate needs to be submitted and approved before progressing onto the next environment. 

**Internet Facing Demonstrator- Gate One**

https://orange.testlab.nhs.uk/

Is a basic environment where consumers can test the GP Connect APIs only, this does not include any Spine capabilities (SDS/PDS/LDAP). There is no authentication required and accessible to all on the internet. The environment allows the consumer application to access the APIs, test the requests and responses and ensure that these can be rendered successfully on the UI. Around 70% of the SCAL requirements can be met in the Internet Facing Demonstrator.

**Opentest - Gate Two** 

https://orange.testlab.nhs.uk/opentest.html


This environment has spine core functionality and gives the consumer application access to LDAP, SSP, SDS and PDS functionality. This stage is only required if a consumer is not PDS compliant through their own integration to SMSP-PDS or via a third party. Opentest is a closed environment accessible only via the VPN token supplied, with predefined endpoints and products. There is no requirement for registration, MPV, DNS registrations or IA Client installation to be completed

Access is requested by contacting Platform Support Desk, further information is found on the following webpage - 

https://digital.nhs.uk/services/path-to-live-environments/opentest-environment

**Integration (INT) - Gate Three and Gate Four**

The INT environment allows consumers to compete end to end testing of their product and validation of the GP Connect requirements. It also allows consumers to interact directly with the GP Connect Providers.  

The set up allows consumers to carry out full end point registration for their product as it will be in Live; this will be dependant on the topography of your system and whether you already have access to INT for any other NHS Digital products. Guidance on set up will be given when this stage is reached. 

