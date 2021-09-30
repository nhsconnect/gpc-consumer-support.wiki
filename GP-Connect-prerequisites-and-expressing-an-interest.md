**Draft**

The GP Connect Direct Care API products have basic interoperability requirements so that they can integrate with other NHS Digital APIs.

Before commencing any development, it is advisable to have read the [GP Connect specifications](http://digital.nhs.uk/services/gp-connect/gp-connect-specifications-for-developers) and the key prerequisites listed below.  

Once you have read the information you will need to submit an expression of interest to the team for approval of your use case. You cannot commence assurance without this.

## Prerequisites

### Technical

* You must have access to the [Health and Social Care Network (HSCN)](https://digital.nhs.uk/services/health-and-social-care-network). The HSCN provides a reliable, efficient, and flexible way for health and care organisations to access and exchange electronic information.

* You must be [Personal Demographics Service (PDS)](https://digital.nhs.uk/Demographics)-compliant or capable of performing a PDS search via NHS Digital or a third-party provider. PDS is the national electronic database of NHS patient details such as name, address, date of birth and NHS number - also known as demographic information. 

### Information governance (IG)
* Data should be stored or processed within the UK. If not, you may have to undergo a risk assessment to ensure the appropriate controls are in place.
NHS and social care organisations can safely locate health and care data, including confidential patient information, in the public cloud. This includes solutions that make use of data offshoring. This [guide](https://github.com/nhsconnect/gpc-consumer-support/blob/master/guidance_on_nhs_and_social_care_use_of_public_cloud_services1.pdf) (PDF) explains the safeguards that must be put in place to do so, including considerations about where the data can be located. 

* You must be able to comply with the GP Connect information governance (IG) model. To comply, you must be able to supply the organisation at which the end user is located or the service they are working on behalf of when they make an API call. Please visit the [Information governance](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-Governance-(IG)) page for further information. 

* You must manage access to your system locally using role-based access control (RBAC). This does not need to be compliant with the national RBAC model and GP Connect products do not require smartcards to control access, though they can be used if already implemented.

* GP Connect products can only be used to support direct patient care of NHS-funded patients, and the care must be clinically led (that is, patient-facing services are not currently supported).

### Clinical safety
* Your organisation must have a clinical safety officer (CSO) and be compliant with [DCB0129 and DCB0160 standards](https://digital.nhs.uk/services/clinical-safety/clinical-risk-management-standards) under the Health and Social Care Act 2021. For more information on clinical risk management standards, please visit the [NHS Digital Clinical Safety Team page](https://digital.nhs.uk/services/clinical-safety). Compliance with DCB0129 and DCB0160 is mandatory under the Health and Social care Act 2012.

If you are confident that you can meet the prerequisites, please express an interest with the GP Connect team by submitting a use case.

## Expressing an interest

The main purpose of the use case is to help the GP Connect team understand how you plan to use GP Connect APIs and the business issue you are looking to address. 

You should email your use case to the GP Connect team ([gpconnect@nhs.net](mailto:gpconnect@nhs.net)), being sure to include the following information as a minimum:

* Detail the business problem you are intending to solve using GP Connect (for Send Document, include evidence that GPs are already receiving this type of information in another format - for example, fax, letters, and so on)

* Detail which of the products you intend to develop

* Detail how GP Connect will be used in practice to benefit patients and staff

* Detail any end-user organisations you are currently working with

* Provide details of your clinical safety officer and, where available, send your clinical risk management process documentation

Following the approval of a use case, development work should be started within 6 months of use case approval. If this date is missed, a review or new submission of the use case will be required. Changes or additional development will also require a review or new use case submission.

Once your use case has been received, we will respond within 14 calendar days. Subject to approval of the use case, the next steps are:

* The GP Connect team will support you through the assurance process through to go live. A GP Connect service practitioner will discuss the assurance process and artefacts with you to help you understand the requirements.

* Development work should be started within 6 months of use case approval. If this date is missed, a review or new submission of the use case will be required. Changes or additional development will also require a review or new use case submission.

### Temporary links
These links are to help us while we redesign the Consumer Support Hub. They will eventually be deleted and replaced with links in the right-hand navigation.

* [Home (new)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Home-page)

* [Information governance (IG)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-Governance-(IG))

* [Information governance (IG)](https://github.com/nhsconnect/gpc-consumer-support/wiki/Information-governance-(IG)-(review-version))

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

