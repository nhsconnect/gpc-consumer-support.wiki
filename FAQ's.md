# Frequently Asked Questions

## What do I need to fill in on the EPR form for INT When submitting to Platform Support?
The spreadsheet below is the complete URL for each interaction ID.  Its gives an example for each capability/interaction/fhir Resource 
GPConnect-Foundations-1 urn:nhs:names:services:gpconnect	

### How do I create a CSR File to submit with my EPR form’s?
Ensure the Consumer has the Latest Sub CA and Root CA Cert installed on their machine before creating the CSR file from :- https://digital.nhs.uk/services/path-to-live-environments/integration-environment
Presuming consumer has have OpenSSL installed, here’s the process for generating a CSR and Private Key: just open a command prompt (CMD), navigate to whatever folder they want the CSR to go into (e.g. C:\Users\johnsmith\Desktop), and enter the details highlighted (just hitting ‘return’ at all the other prompts) 
	C:\Users\johnsmith\Desktop>openssl req -out <FQDN>.csr -new -newkey rsa:2048 -nodes -keyout <FQDN>.key 
	Generating a 2048 bit RSA private key 
	......................................................+++ 
	..........+++ 
	writing new private key to 'client.ncrs.nhs.uk.key' 
	----- 
	You are about to be asked to enter information that will be incorporated 
	into your certificate request. 
	What you are about to enter is what is called a Distinguished Name or a DN. 
	There are quite a few fields but you can leave some blank 
	For some fields there will be a default value, 
	If you enter '.', the field will be left blank. 
	----- 
	Country Name (2 letter code) [AU]:
	State or Province Name (full name) [Some-State]: 
	Locality Name (eg, city) []: 
	Organization Name (eg, company) [Internet Widgits Pty Ltd]: 
	Organizational Unit Name (eg, section) []: 
	Common Name (e.g. server FQDN or YOUR name) []:<FQDN> 
	Email Address []: 
o	
	Please enter the following 'extra' attributes 
	to be sent with your certificate request 
	A challenge password []: 
	An optional company name []:

#### What if some requirements are not applicable as we are not implementing that particular Interaction?
Consumers can implement the interactions based on their own use cases, as long as they indicate what they are compliant with and provide justifications for non compliance. Programme Team should have been made aware of this when use case was submitted. 

##### What if there is a requirement which we cannot meet?
Need to supply a justification which will then be triaged with Tech Architect/BA whether to accept non compliance 




