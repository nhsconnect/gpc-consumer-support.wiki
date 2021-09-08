**Draft**

The GP Connect Direct Care API products have basic interoperability requirements so that they can integrate with other NHS Digital APIs.

Before commencing any development, it is advisable to have read the [GP Connect specifications](http://digital.nhs.uk/services/gp-connect/gp-connect-specifications-for-developers) and the key prerequisites listed below.  

Once you have read the information you will need to submit an expression of interest to the team for approval of your use case. You cannot commence assurance without this.

## Prerequisites

### Technical

* You must have access to the [Health and Social Care Network (HSCN)](https://digital.nhs.uk/services/health-and-social-care-network). The HSCN provides a reliable, efficient, and flexible way for health and care organisations to access and exchange electronic information.

* You must be [Personal Demographics Service (PDS)](https://digital.nhs.uk/Demographics)-compliant or capable of performing a PDS search via NHS Digital or a third-party provider. PDS is the national electronic database of NHS patient details such as name, address, date of birth and NHS number - also known as demographic information. 

### Information Governance (IG)
* Data should be stored or processed within the UK. If not, you may have to undergo a risk assessment to ensure the appropriate controls are in place.
NHS and social care organisations can safely locate health and care data, including confidential patient information, in the public cloud. This includes solutions that make use of data off-shoring. This [guide](https://github.com/nhsconnect/gpc-consumer-support/blob/master/guidance_on_nhs_and_social_care_use_of_public_cloud_services1.pdf) (PDF) explains the safeguards that must be put in place to do so, including considerations about where the data can be located. 

* You must be able to comply with the GP Connect information governance (IG) model. To comply, you must be able to supply the organisation at which the end user is located or the service they are working on behalf of when they make an API call. Please visit the [Information governance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-Governance-(IG)) page for further information. 

* You must manage access to your system locally using role-based access control (RBAC). This does not need to be compliant with the national RBAC model and GP Connect products do not require smartcards to control access, though they can be used if already implemented.

* GP Connect products can only be used to support direct patient care of NHS-funded patients, and the care must be clinically led (that is, patient-facing services are not currently supported).

### Clinical Safety
Your organisation must have a clinical safety officer. Information standards underpin national healthcare initiatives from the Department of Health, NHS England, the Care Quality Commission, and other national health organisations. They provide the mechanism for introducing requirements to which the NHS, those with whom it commissions services and its IT system suppliers, must conform.

The following two standards relating to clinical safety are accepted for publication under section 250 of the Health and Social Care Act 2012 by the Data Coordination Board (DCB). In line with current DCB practice, each standard comprises:

* a specification, which defines the requirements and conformance criteria to be met by the user of the standard - how these requirements are met is the responsibility of the user
* implementation guidance, which provides an interpretation of the requirements and, where appropriate, defines possible approaches to achieving them

Compliance with DCB0129 and DCB0160 is mandatory under the Health and Social Care Act 2012 ([Clinical risk management standards - NHS Digital](https://digital.nhs.uk/services/clinical-safety/clinical-risk-management-standards)).

## Express an interest by submitting a use case 

If you meet the prerequisites and have a product that can integrate with GP Connect, you should express an interest with the GP Connect Team by submitting a use case. If you need advice and guidance please email [gpconnect@nhs.net](mailto:gpconnect@nhs.net).

The main purpose of the use case is to help the GP Connect team understand how you plan to use GP Connect APIs and the business issue you are looking to address. You should email your use case to the GP Connect team ([gpconnect@nhs.net](mailto:gpconnect@nhs.net)).

Your use case should include the following information:

* Detail the business problem you are intending to solve using GP Connect (for Send Document, include evidence that GPs are already receiving this type of information in another format - for example, fax, letters, and so on)

* Detail how GP Connect will be used in practice to benefit patients and staff

* Detail which of the GP Connect products you will use to benefit patients and staff 

* Detail any end-user organisations you are currently working with

* Provide details of your Clinical Safety Officer

**When we receive your use case, we'll respond within 14 days.**

Following the approval of a use case, development work should be started within 6 months of use case approval. If this date is missed, a review or new submission of the use case will be required. Changes or additional development will also require a review or new use case submission.

On approval of a use case, the GP Connect team will support you through the [assurance process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Assurance-Process-Overview-%E2%80%93-Consumer-Assurance-Process) in order for a GP Connect API product to go live. A GP Connect service practitioner will discuss the assurance process and artifacts with you to help you understand the requirements detailed in the assurance process.
  
When you start development, a Teams page will be set up to enable you to communicate directly with the GP Connect team. 

***
This site is structured under the main page headers listed below. Click on each header to see more information:

* [Home Page](https://github.com/nhsconnect/gpc-consumer-support/wiki/Home-Page)

* [Information Governance (IG)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-Governance-(IG)-Draft)

* [Assurance Process Overview – Consumer Assurance Process](https://github.com/nhsconnect/gpc-consumer-support/wiki/Assurance-Process-Overview-%E2%80%93-Consumer-Assurance-Process)

* [Going Live](https://github.com/nhsconnect/gpc-consumer-support/wiki/Going-Live)

* [Contact Us](https://github.com/nhsconnect/gpc-consumer-support/wiki/Contact-Us)

* [FAQ](https://github.com/nhsconnect/gpc-consumer-support/wiki/FAQ)