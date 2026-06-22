The GP Connect Direct Care API products have basic interoperability requirements so that they can integrate with other NHS England APIs.

Before you start developing, read the [GP Connect specifications](http://digital.nhs.uk/services/gp-connect/gp-connect-specifications-for-developers) and the key prerequisites listed below.  

Once you have read the information you will need to submit an expression of interest to the team for approval of your use case. You cannot begin assurance without this.

## Prerequisites

### Technical

* You must have access to the [Health and Social Care Network (HSCN)](https://digital.nhs.uk/services/health-and-social-care-network). The HSCN provides a reliable, efficient, and flexible way for health and care organisations to access and exchange electronic information.

* You must be [Personal Demographics Service (PDS)](https://digital.nhs.uk/Demographics)-compliant or capable of performing a PDS search via NHS England or a third-party provider. PDS is the national electronic database of NHS patient details such as name, address, date of birth and NHS number - also known as demographic information. 

* It is now mandatory that all User Interfaces are compliant with 'AA' standard of the WCAG2.2 guidelines. You will be asked to confirm this as part of the assurance process. There is further information in the [NHS Service Manual](https://service-manual.nhs.uk/) and on the [NHSE Standards for web products](https://digital.nhs.uk/about-nhs-digital/standards-for-web-products) guidance. 

### Information governance (IG)
* Data should be stored or processed within the UK. If not, you may have to undergo a risk assessment to ensure the appropriate controls are in place.
NHS and social care organisations can safely locate health and care data, including confidential patient information, in the public cloud. This includes solutions that make use of data offshoring. The [NHS and social care data: off-shoring and the use of public cloud services](https://github.com/nhsconnect/gpc-consumer-support/blob/master/guidance_on_nhs_and_social_care_use_of_public_cloud_services1.pdf) guide explains the safeguards that must be put in place to do so, including considerations about where the data can be located. 

* You must be able to comply with the GP Connect information governance (IG) model. To comply, you must be able to supply the organisation at which the end-user is located or the service they are working on behalf of when they make an API call. Please visit the [Information governance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-Governance-(IG)) page for further information. 

* System Authentication Guidance - GP Connect doesn't mandate the use of smartcards, although these can be used if required.
However, GP Connect does require suppliers to implement local role-based access control (RBAC) to ensure that only appropriate individuals are able to access patient information. Further information can be found here: [NHS England: multi-factor authentication (MFA) policy - NHS England Digital](https://digital.nhs.uk/cyber-and-data-security/guidance-and-resources/multi-factor-authentication-mfa-policy/nhs-england-multi-factor-authentication-policy)

The documents below also give further information on this requirement:

-[GP System Interface Mechanism Requirements V1](https://github.com/nhsconnect/gpc-consumer-support/blob/master/HSCIC-FNT-TO-TAR-0110.01%20GP%20Systems%20Interface%20Mechanism%20Requirements%20V1%20-%200.10.docx)

-[Information Governance - Digital Care Services (DCS) Capabilities & Standards - Confluence (atlassian.net)](https://gpitbjss.atlassian.net/wiki/spaces/DCSDCS/pages/1391134230/Information+Governance)

* GP Connect products can only be used to support direct patient care of NHS-funded patients, and the care must be clinically led (that is, patient-facing services are not currently supported).

### Clinical safety
* Your organisation must have a clinical safety officer (CSO) and be compliant with [DCB0129 and DCB0160 standards](https://digital.nhs.uk/services/clinical-safety/clinical-risk-management-standards) under the Health and Social Care Act 2021. For more information on clinical risk management standards, please visit the [NHS England Clinical Safety Team page](https://digital.nhs.uk/services/clinical-safety). Compliance with DCB0129 and DCB0160 is mandatory under the Health and Social care Act 2012.

**Your Clinical safety officer must:** 

-Review the consumer supplier's clinical safety case report and hazard log and have accepted and mitigated any relevant clinical risks

-Establish their own clinical safety case report and hazard log in readiness for the implementation of GP Connect, making sure any relevant clinical risks and mitigations passed from the supplier have been included
Read more about [clinical safety and the hazard log](https://github.com/nhsconnect/gpc-consumer-support/wiki/Clinical-Safety-Guidance-and-Hazard-Log)

### Consumer Topologies
As you develop your consumer supplier system it is important to consider how your consumer system will interact with GP Connect. The specification pages below contain important information on consumer topologies and explain which organisations need ASIDs and party keys. Please review this information before you develop your product.

* [Access Record: HTML - System Topologies](https://webarchive.nationalarchives.gov.uk/ukgwa/20240628210803/https://developer.nhs.uk/apis/gpconnect-0-7-4/integration_system_topologies.html)

* [Access Record: Structured – System topologies](https://gpc-structured-1-5-0.netlify.app/integration_system_topologies.html)

> **Note: GP Connect consumer supplier systems must have a unique ASID per organisation using the consumer system. Where GP Connect consumer applications are hosted or provisioned by another organisation, the ASID sent in the Ssp-From header and the requesting_organization resource sent in the JWT must reflect the organisation from where the request originated, rather than the hosting organisation.**


### Connection Agreement 
To complete the assurance process and before going live, the connecting party will be required to sign a Connection Agreement. This agreement outlines the responsibilities, obligations and terms of use for the consumers. The Connection Agreement covers other NHS England products, so you may already have signed a copy from another integration. If you have, you will be required to sign again to agree to the GP Connect terms.

You can see a draft copy at [Operations - NHS England](https://digital.nhs.uk/services/partner-onboarding/operations#connection-agreement.). A bespoke copy will be provided by your assurance lead during the assurance process.

## Expressing an interest

The main purpose of the use case is to help the GP Connect team understand how you plan to use GP Connect APIs and the business issue you are looking to address. 

You can submit your use case directly to the GP Connect team by completing a [use case submission form](https://digital.nhs.uk/services/gp-connect/direct-care-apis-use-case-submission-form).

Following the approval of a use case, development work should be started within 6 months of use case approval. If this date is missed, a review or new submission of the use case will be required. Changes or additional development will also require a review or new use case submission.

Once your use case has been received, we will respond within 14 calendar days. Subject to approval of the use case, the next steps are:

* The GP Connect team will support you through the assurance process through to go live. A GP Connect service practitioner will discuss the assurance process and artefacts with you to help you understand the requirements.

* Development work should be started within 6 months of use case approval. If this date is missed, a review or new submission of the use case will be required. Changes or additional development will also require a review or new use case submission.