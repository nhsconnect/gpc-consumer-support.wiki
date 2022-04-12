<img src="https://github.com/nhsconnect/gpc-consumer-support/blob/master/GP Connect Consumer Assurance process overview NEW HTML APPTS.jpg" alt="Consumer process overview for Access Record: HTML and Appointment Management" class="center"><br>

The assurance process for Access Record: HTML and Appointment Management comprises 4 gates:

## Gate 1

**Gate 1 entry criteria:** 

* must have a developed product ready that is ready to integrate 
* must be meeting the clinical safety prerequisite 
* must be able to meet the IG prerequisite 

The internet-facing [demonstrator](https://orange.testlab.nhs.uk/) (or Orange Test Lab) is a basic environment that gives consumers the ability to test the GP Connect APIs only. It does not include any of the Spine capabilities (SDS/PDS/LDAP). 

The aim of this stage is to allow the consumer to integrate their product with the GP Connect API and ensure that the API requests and responses can be presented successfully. 

There is no authentication required for this environment and it is accessible via the internet - [GP Connect demonstrator and developer tools](https://orange.testlab.nhs.uk/).

Around 70% of the conformance requirements in the SCAL can be met at Gate 1 and evidence from this environment will need to be submitted to support these requirements. Sign-off by NHS Digital subject matter experts (SMEs) will be required before you can progress to the next gate.

### Test scripts 

Refer to the links in [assurance overview](https://github.com/nhsconnect/gpc-consumer-support/wiki/Assurance-process-overview) or the SCAL for the test scripts.

## Gate 2

**Gate 2 entry criteria:** 

* successful completion of Gate 1
* consumers who have not previously integrated with spine capabilities (SDS, PDS, LDAP)

The purpose of this gate is to add in the Spine core functionality that makes up the end-to-end GP Connect message. This is done via the OpenTest environment and gives the consumer application access to LDAP, SSP, SDS and PDS messages as well as GP Connect. 

OpenTest is a closed environment accessible only via the VPN token supplied, with predefined endpoints and products. There is no requirement for registration, MPV, DNS registrations or IA client installation to be completed.

Access is requested by contacting the [Platforms support desk](mailto:itoc.supportdesk@nhs.net). You can read more information at [OpenTest environment](https://digital.nhs.uk/services/path-to-live-environments/opentest-environment).

Similar to Gate 1, there are conformance requirements in the SCAL that you need to meet at Gate 2, and you should submit evidence from this environment to support these requirements. We require sign-off by NHS Digital subject matter experts (SMEs) before you can progress to the next gate. 

Depending on your PDS/SDS/LDAP status, this gate may not be required. The assurance team will be able to advise on this.

## Gate 3

**Gate 3 entry criteria:** 

* successful completion of Gate 2
* HSCN connection 
* consumer system topology has been decided to enable INT set up (see [Assurance process overview](https://github.com/nhsconnect/gpc-consumer-support/wiki/Assurance-process-overview)).
* PDS compliance is complete or is available in INT for testing 

The INT environment allows consumers to complete full end-to-end testing of their product and validation of the GP Connect requirements. 

To enter this environment, consumers need to have a minimum viable product and the setup allows consumers to carry out a full endpoint registration, as it will be in Live. You may already have access to INT from another NHS Digital integration. If this is the case your product can be updated with the relevant GP Connect interactions. 

Setup is managed by the NHS Digital Platforms team. Find out more at [Integration environments](https://digital.nhs.uk/services/path-to-live-environments/integration-environment).

We also have some guidance notes on [How to get INT set up](https://github.com/nhsconnect/gpc-consumer-support/blob/master/INT%20Set%20Up%20Guide%20v2.pdf). 

Similar to the other gates, there are conformance requirements in the SCAL that you need to meet at Gate 3, and you should submit evidence from this environment to support these requirements. We require sign-off by NHS Digital subject matter experts (SMEs) before you can progress to the next gate.

## Gate 4

**Gate 4 entry criteria:**

* successful completion of Gate 3 
* Solutions Assurance to provide provider test data 

The purpose of Gate 4 is to allow consumers to interact directly with the GP Connect providers in an environment that they have provisioned which reflects the live environment and the validation rules each provider has implemented.

Testing takes place in the INT environment so there is no additional setup required. Additional test data will be provided by Solutions Assurance to allow for this testing.

There are unlikely to be any requirements left in the SCAL to meet at this point unless some are carried over from a previous gate.

To exit this gate, we require an email statement confirming that testing has taken place with all provider systems in INT and no issues have been found. 

### Technical conformance
When your SCAL has been approved, NHS Digital's Solutions Assurance team will create and issue a technical conformance certificate that finalises the assurance process.

The technical conformance certificate gives you the approval to deploy your consumer product into Live in conjunction with your end-user once a connection agreement has been signed.

### Information for community and social care consumers

Recent agreements have enabled new care settings to access a reduced view of the patient record via Access Record: HTML. Please see the [guidance page](https://github.com/nhsconnect/gpc-consumer-support/wiki/Developing-a-restricted-Access-Record:-HTML-view)guidance page for information on the areas in which specific care settings can be accessed and by which roles.  
