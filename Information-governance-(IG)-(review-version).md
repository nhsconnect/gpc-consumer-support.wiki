*Draft

In order to meet the specification for Access Record: HTML, Access Record: Structured and Appointment Management, you must provide the organisation in the JWT header which is reflective of the organisation or service from which the request originates. For example, you may send:

a) the physical location where the user is logged in

b) the service whom the user is working on behalf of (these may not always have static physical locations)

c) a combination of a and b where the consumer system is being developed on behalf of (for example) a shared care record or trust

This information is vital for audit purposes and is in line with GDPR Legislation, Article 5 _([Art. 5 GDPR – Principles relating to processing of personal data | General Data Protection Regulation (GDPR) (gdpr-info.eu)](https://gdpr-info.eu/art-5-gdpr/))_.

NHS Digital is a Joint Data Controller for the GP Connect products. This granularity of access is required to determine 'Purpose of Access' where multiple services are being offered by larger organisations. If only the highest level of ODS Code is used, this may lead to ambiguity in relation to why the patient data has been accessed. The requirement allows us in our Joint Data Controller relationship with the GP practice to comply with the following stipulations under Article 5 of the GDPR Legislation:

_Personal Data shall be:_

_a. processed lawfully, fairly and in a transparent manner in relation to the data subject (‘lawfulness, fairness and transparency’);_

_b. collected for specified, explicit and legitimate purposes and not further processed in a manner that is incompatible with those purposes; further processing for archiving purposes in the public interest, scientific or historical research purposes or statistical purposes shall, in accordance with [Article 89](https://gdpr-info.eu/art-89-gdpr/)(1), not be considered to be incompatible with the initial purposes (‘purpose limitation’);_

Below is a fictional worked example, to aid understanding.

Springfield Care Record is accessed at the following organisations:

| Code | Organisation |
| ------ | ------------------------------------ |
| ABC1  | Holby City Hospital |
| AB2  | Seattle Grace Teaching Hospital  |
| AB3  | Mercy Hospital  |
| ABC4  | Shady Acres Mental Hospital  |
| ABD1 | Shady Pines Retirement Home  |
| ABF2 | Community General Hospital LA  |

Users may work across these services, but when working on behalf of one service the Springfield Care Record populates the ODS Code of the organisation the user is working on behalf of and/or located at in the JWT header to fully comply with the audit requirements of GP Connect, and in turn comply with the GDPR legislation.

## DPIA - Data Protection Impact Assessment
This [Data Protection Impact Assessment](https://github.com/nhsconnect/gpc-consumer-support/blob/master/Data%20Protection%20Impact%20Assessment%20%20-%20%20IAR0000767%20GP%20Connect%20externally%20facing%201.0.pdf) has been undertaken during the development of the GP Connect service to enable NHS Digital to systematically identify and minimise the privacy and data protection risks of the introduction of this new service. Organisations that use GP Connect and consumers who have developed a system that incorporates GP Connect capabilities should use this document to understand NHS Digital’s and their responsibilities as a controller or processor as part of GP Connect.

### Temporary links
These links are to help us while we redesign the Consumer Support Hub. They will eventually be deleted and replaced with links in the right-hand navigation.

* [Home (new)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Home-page)

* [Information governance (IG)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-governance-(IG)-(review-version))

* [Prerequisites](https://github.com/nhsconnect/gpc-consumer-support/wiki/GP-Connect-prerequisites-and-expressing-an-interest)

* [Assurance process overview – consumer assurance process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Assurance-Process-Overview-%E2%80%93-Consumer-Assurance-Process)

  * [Access Record: HTML and Appointment Management assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Access-Record:-HTML-and-Appointment-Management-assurance)

  * [Access Record: Structured assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Access-Record:-Structured-assurance)

  * [---- Gate 1](https://github.com/nhsconnect/gpc-consumer-support/wiki/Gate-1-%E2%80%93-Test-in-internet-facing-demonstrator)

  * [---- Gate 2](https://github.com/nhsconnect/gpc-consumer-support/wiki/Gate-2-%E2%80%93-Test-in-OpenTest-environment)

  * [---- Gate 3](https://github.com/nhsconnect/gpc-consumer-support/wiki/Gate-3-%E2%80%93-Test-in-Integration-(INT)-environment)

  * [---- Gate 4](https://github.com/nhsconnect/gpc-consumer-support/wiki/Gate-4-%E2%80%93-Test-in-Integration-(INT)-against-the-providers)

  * [---- Clinical assurance for Access Record: Structured](https://github.com/nhsconnect/gpc-consumer-support/wiki/Clinical-assurance-for-Access-Record:-Structured)

  * [Send Document assurance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-assurance)

  * [---- Send Document prerequisites](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-prerequisites)

  * [---- Send Document – Mesh and ITK3](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-%E2%80%93-Mesh-and-ITK3)

  * [---- Send Document – Gate 3](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-%E2%80%93-Gate-3)

  * [---- Send Document – Gate 4](https://github.com/nhsconnect/gpc-consumer-support/wiki/Send-Document-%E2%80%93-Gate-4)

* [Going live](https://github.com/nhsconnect/gpc-consumer-support/wiki/Going-Live)

* [Contact us](https://github.com/nhsconnect/gpc-consumer-support/wiki/Contact-Us)
