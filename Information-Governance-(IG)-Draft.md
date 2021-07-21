**Draft**

In order to meet the specification for Access Record: HTML, Access Record: Structured and Appointment Management, you must provide the organisation in the JWT header which is reflective of the organisation or service from which the request originates. For example, you may send:

a) the physical location where the user is logged in

b) the service whom the user is working on behalf of (these may not always have static physical locations)

c) a combination of a and b where the consumer system is being developed on behalf of a shared care record or trust

This information is vital for audit purposes and is in line with GDPR Legislation, Article 5 ([Art. 5 GDPR – Principles relating to processing of personal data | General Data Protection Regulation (GDPR) (gdpr-info.eu)](https://gdpr-info.eu/art-5-gdpr/)).

NHS Digital is a Joint Data Controller for the GP Connect products. This granularity of access is required to determine 'Purpose of Access' where multiple services are being offered by larger organisations. If only the highest level of ODS Code is used, this may lead to ambiguity in relation to why the patient data has been accessed. The requirement allows us in our Joint Data Controller relationship with the GP practice to comply with the following stipulations under Article 5 of the GDPR Legislation:

_Personal Data shall be:_

_a. processed lawfully, fairly and in a transparent manner in relation to the data subject (‘lawfulness, fairness and transparency’);_

_b. collected for specified, explicit and legitimate purposes and not further processed in a manner that is incompatible with those purposes; further processing for archiving purposes in the public interest, scientific or historical research purposes or statistical purposes shall, in accordance with Article 89(1), not be considered to be incompatible with the initial purposes (‘purpose limitation’);_

Below is a worked example, to aid understanding.

Leeds Care Record is accessed at the following organisations:

| Code | Organisation |
| ------ | ------------------------------------ |
| RR8  | LEEDS TEACHING HOSPITALS NHS TRUST |
| RGD  | LEEDS AND YORK PARTNERSHIP NHS FOUNDATION TRUST  |
| RY6  | LEEDS COMMUNITY HEALTHCARE NHS TRUST  |
| 8AV47  | ST GEMMA'S HOSPICE  |
| 8AV11 | SUE RYDER (WHEATFIELDS HOSPICE)  |

Users may work across these services, but when working on behalf of one service the Leeds Care Record populates the ODS Code of the organisation the user is working on behalf of and/or located at in the JWT header to fully comply with the audit requirements of GP Connect, and in turn comply with the GDPR legislation.

***
This site is structured under the main page headers listed below. Click on each header to see more information:

* [Home Page](https://github.com/nhsconnect/gpc-consumer-support/wiki/Home-Page)

* [GP Connect Prerequisites and expressing an interest](https://github.com/nhsconnect/gpc-consumer-support/wiki/GP-Connect-Prerequisites-and-expressing-an-interest)

* [Assurance Process Overview – Consumer Assurance Process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Assurance-Process-Overview-%E2%80%93-Consumer-Assurance-Process)

* [Going Live](https://github.com/nhsconnect/gpc-consumer-support/wiki/Going-Live)

* [Contact Us](https://github.com/nhsconnect/gpc-consumer-support/wiki/Contact-Us)

* [FAQ](https://github.com/nhsconnect/gpc-consumer-support/wiki/Frequently-Asked-Questions)

