# DRAFT version 

Create a new certificate signing request (CSR) with the following details:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Common Name (CN): FQDN on your endpoint* (see ‘Issued To’ on your existing cert)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Keylength: 2048

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Country: GB

Leave all the other fields blank or as the default.

*The FQDN on your endpoint will have the format: gpc-\<ODS Code\>.\<Domain\>.nhs.uk


Send the CSR to the DIR Team ([dir@nhs.net](mailto:dir@nhs.net)) along with your party key if you have that.

If your old certificate was issued by the NHS Level 1A SubCA, download the new Level 1 Sub CA from here: [http://nww.digital.nhs.uk/dir/downloads/pki/](http://nww.digital.nhs.uk/dir/downloads/pki/).
