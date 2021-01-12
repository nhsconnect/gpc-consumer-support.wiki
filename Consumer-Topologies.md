# Consumer Topologies

As you develop your consumer supplier system it is important to consider how your consumer system will interact with GP Connect.  
The link below contains important information on consumer topologies and explains which organisations need ASIDS and Party Keys.  Please review this information before you develop your product and submit your SCAL.

https://developer.nhs.uk/apis/gpconnect-0-7-3/integration_system_topologies.html

****Please Note****

**GP Connect consumer supplier systems must have a unique ASID per organisation using the consumer system.  Where GP Connect consumer applications are hosted or provisioned by another organisation, the ASID sent in the Ssp-From header, and the requesting_organization resource sent in the JWT must reflect the organisation from where the request originated, rather than the hosting organisation.**