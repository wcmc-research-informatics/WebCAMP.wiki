# Application and Review (ePAR)

ePAR is WebCAMP's application and review module and the entry point into the system for requests and research protocols that require a formal application process. ePAR allows CTSA administrators to create custom application formats and requirements to meet specific needs, and to maintain different "application types", with differing content, to meet different needs. For example, applications for a KL2 training program will typically use WebCAMP's Trainee Application Form as the face page, while applications for pilot funding will typically use the Protocol Summary Page. Each of these forms, examples of a set of forms available through WebCAMP, is itself customizable in terms of specific content.

ePAR intelligently models and supports typical application workflow, including application initiation, content authoring, a potentially iterative review process, and amendments subsequent to approval, as depicted in the table below. Application approval triggers the creation of a permanent project record, to which WebCAMP links all activity related to the project (e.g., resource utilization, progress reports, regulatory updates, publications, and subsequent peer-reviewed funding).

<p align="center">
    <img src="https://ctsc.med.cornell.edu/WebCampSiteApp/img/eParLifeCycle.png" width="400" />
</p>

# Census and Protocol Tracking 
WebCAMP's Census and Protocol Tracking module is its oldest module (and at one time was its only module). As such, it maintains the look-and-feel and primary functions of WebCAMP's predecessor system, CAMP. Although the look is similar, the underlying functionality has been substantially enhanced, and the module continues to be relevant to many centers that use WebCAMP.

Since this module is the primary access point to information about research participants, which may contain PHI, it is typically accessed by a select group of administrative, nursing and regulatory staff. It offers access through data-entry screens and reports to WebCAMP's primary data elements, including protocols, investigators, participant encounters and resource utilization, as well as research outcomes such as publications and grants.

All research participant scheduling is administered through the Census and Protocol Tracking module. Scheduling functions include a scheduling grid on which scheduled participant encounters and scheduled use of other resources such as equipment and staff can viewed and modified, as well as scheduling request processing tools that support request => schedule workflow for research patients/participants.

The Census and Protocol Tracking module also supports the tracking of regulatory information including IRB and IACUC approval, renewal and expiration and FDA licenses (INDs, IDEs) linked to CTSA-supported projects. A wide range of both pre-defined and user-defined reporting functions are available.

<p align="center">
    <img src="https://ctsc.med.cornell.edu/WebCampSiteApp/img/census.jpg" width="200" />
</p>

# Resource Requests and Utilization Tracking
WebCAMP's Resource Utilization Tracking module supports core workflow, and includes the CUICForms (Core Utilization Immediate Collection) module for creating custom resource request forms, as well as the Utilization Tracking component that allows cores to manage and report on the resources they provide to specific investigators and/or research projects.

The figure to the right displays many of the options available to a core when designing a resource request form. Once the form has been configured, WebCAMP produces a URL that is unique to the form and can be provided directly to users or embedded in a public Web site. When a user connects to the form via the URL, s/he is led through a dialog that is dictated by the setup of the form. Submission of the form can trigger an e-mail alert to designated core leaders, who can use links embedded within the e-mail alert to either claim a new task (e.g., an request for a biostatistical consultation) or delegate it to other staff within the core. This, in turn, records in WebCAMP that the request has been addressed, the date it was addressed, and the identity of the responsible staff person.

CUICForms have the flexibility to be designed for a wide range of uses. Examples can range from requests for biostatistical consultation or use of informatics resources (e.g., REDCap), to submission of scheduling requests by research coordinators, to registration for courses and CTSA-sponsored events. When CUICForms are used to support scheduling requests, WebCAMP offers special scheduling tools to aid in the processing of the requests.

In addition to their use-case for resource requests, CUICForms can also be configured as an easy mechanism to record actual resource provision without logging into WebCAMP. When configured this way, CUICForms can be used for tasks such as recording ad hoc consultations and recording meetings between CTSA staff and research teams.

All CUICForms requests flow into WebCAMP's master records of resource utilization, which can be accessed, edited and reported through the Utilization Tracking component of the Resource Utilization Tracking module. Access to the Resource Utilization Tracking module is core-specific, allow staff of individual cores, or resource providers, to view, edit and report on their own core's data without the ability to access other cores' data. CTSA administrative staff, evaluation staff, and appropriate others, can be granted cross-core access rights. These can be thought of as a "super-user" option that makes it possible to generate reports that combine data across multiple cores.

<p align="center">
    <img src="https://ctsc.med.cornell.edu/WebCampSiteApp/img/CUIC.JPG" width="600" />
</p>

# Participant Scheduling
WebCAMP offers broad support for the scheduling of research participant encounters and associated rooms, beds, staff and physical resources (e.g., equipment). Scheduling functionality includes:
* **Support for Web-based scheduling requests by study teams:** Using WebCAMP's CUICForms module, a component of Resource Utilization Tracking, sites can create and customize request forms for participant visits and/or admissions.
* **Tools to process scheduling requests:** Schedulers easily review and process new scheduling requests.
* **Scheduling reports:** Nursing staff can generate a report of scheduled participants for a particular day, week or other time frame. Reports can be customized and can optionally include blank columns for entry of notes within the research clinic setting.
* **Scheduling grid:** Schedulers, nursing staff and others can view the current day's schedule via a scheduling grid, with easy point-and-click and drag-and-drop options to adjust previously scheduled visits and mark visits as begun, completed, cancelled or no-show.
* **Visit profiles:** Protocol-specific visit profiles can be defined and then linked to individual visits at the time of scheduling. Profiles specify attributes of a particular visit type, which can include a detailed listing of actions to be carried out by nursing staff (procedures, blood draws, etc.) over the course of the visit. On the day of the visit, a custom flowsheet can be generated for use by nursing staff to ensure that visit requirements are carried out per the protocol. Visit profiles can also be used to auto-record of all services provided during a particular participant visit, ensuring complete data for tracking and billing purposes.
* **Cost-sharing and billing:** Visits (including different visit types, as defined by your site) and services provided during visits can be linked to unit costs (rates). WebCAMP's billing and cost sharing module (rTABS) combines unit costs with records of service provision to generate bills. Project-specific budgets can specify different subsidy levels for different projects, which are then incorporated into billing to compute actual amount owed. 
# Billing and Cost Sharing (rTABS)
WebCAMP's cost-sharing module, entitled rTABS (research Tracking and Billing System), offers a unique, research-specific approach to billing that considers not only standard costs, but also project-specific subsidies, when computing amount billed.

View bill sample here:
<p align="center">
    <img src="https://ctsc.med.cornell.edu/WebCampSiteApp/img/rTABS.jpg" width="600" />
</p>

<p align="center">
    <img src="https://ctsc.med.cornell.edu/WebCampSiteApp/img/funnel.JPG" width="600" />
</p>

# Investigator Surveys (PROMPTR)

PROMPTR (Progress Reporting and Outcomes Measurement to Promote Translational Research) is WebCAMP's investigator survey module. It facilitates the reporting of progress and outcomes by investigators, trainees and alumni through specialized surveys. PROMPTR is versatile and is comprised of three main components: A survey designer; survey forms; and an administrative dashboard. Important features of PROMPTR surveys include:

* Pre-population with data already known in WebCAMP: This feature eliminates the redundant reporting that often occurs with standalone survey instruments. Investigators are presented with existing data about their projects, and asked to simply apply any updates and verify that the information is complete and correct.

* Direct and immediate flow of investigator responses into WebCAMP: PROMPTR surveys offer a direct window into WebCAMP for investigators, making updates available to WebCAMP's reporting tools immediately upon entry.

* Customizability with structure: PROMPTR surveys are neither open-ended nor pre-defined. Instead, they offer a wide array of customizable pre-built forms that leverage WebCAMP's data elements to ensure integration of all input into the WebCAMP database, while also allowing sites to incorporate user-defined fields and forms in cases where the desired data are highly site-specific.

* Data flow from Pubmed: PROMPTR utilizes a pubmed interface to facilitate the entry of new publications and reduce data-entry errors. An investigator providing information on a new peer-reviewed journal article can type Pubmed ID and allow WebCAMP to pull the entire citation from Pubmed automatically. Additionally, PROMPTR offers a search feature that lists all Pubmed articles linked to a particular investigator name. This search routine utilizes a unique algorithm for author name disambiguation, assisting in the correct identification of publications based on information in WebCAMP, even when the author name is a common name.

* Data flow from PHS grants database: As with the Pubmed interface, WebCAMP is able to access a comprehensive PHS grant database housed at Weill Cornell Medicine and derived from data posted at the NIH ExPORTER site ,to assist investigators in finding and entering PHS grants they have received.

PROMPTR surveys can be designed to center around either “projects” (typically research studies) or “people”. Common use cases for PROMPTR include (a) alumni follow-up surveys (where built-in form options include personal/updated contact information, URM status, current position/employment, publications and grants attained since graduation, and relationships with prior mentors); (b) data collection for CTSA Annual Report (where built-in form options include inclusion enrollment updates for human subject studies, updates to study team members, and publications, grants and inventions/patents resulting from CTSA support; (c) data collection for the participating faculty list in re-application training tables (where built-in form options include a mentoring record form compatible with NIH Training Table 2 and a “current grants” form). A structured, optional “Satisfaction” form is also available in PROMPTR to facilitate the collection of feedback on specific resources your hub has provided, or on your hub as a whole.

<p align="center">
    <img src="https://ctsc.med.cornell.edu/WebCampSiteApp/img/promptr.JPG" width="600" />
</p>

# CTSA Annual Reporting
The purpose of the CTSA Annual Reporting module in WebCAMP is to make maximum use of data already collected in WebCAMP to facilitate the CTSA annual reporting process. It offers tools for:

* **Compiling and managing the APR publication list:** Publications entered by CTSA staff or by investigators through PROMPTR flow directly into the publication list. Users can also use a WebCAMP tool to search Pubmed for current and past TL1, KL2 and UL1 grant numbers. The publication list is able to synchronize itself with data in PubMed and display information about Public Access Policy compliance for individual publications. In addition, it offers mechanisms for easy transfer of the WebCAMP publication list into MyNCBI, as well as a mechanism to transfer from MyNCBI to WebCAMP publications that may have been found by MyNCBI and are not yet in WebCAMP. When WebCAMP is used for publication compilation across successive years, it contains a history of which publications have been reported and can thereby prevent repeat reporting of the same publications, while enabling reporting of slightly older publications that may have been non-compliant in the past and have since then been brought into compliance.

* Compiling trainee rosters and generating PDF versions of rosters, diversity tables, and training individual progress reports for upload to the RPPR.

* Compiling pilot project list and generating PDF version of pilot progress reports in the NCATS-required format. Note that as of August 2021 (WebCAMP version 6.1c and later), WebCAMP is able to generate pilot progress reports in new NIH-defined template format that allows for the parsing of pilot progress reports for subsequent pooling data across CTSA sites.

* Leveraging WebCAMP data to complete the following additional sections and, where applicable, printing PDF files uploadable to the RPPR:

1. All Personnel Report
2. Clinical trials
3. Technology Transfer (Inventions and Drugs/Devices)

# General Reporting
WebCAMP offers a variety of reporting options, some specific to individual WebCAMP modules (e.g., scheduling reports and PDFs generated for CTSA Annual Reporting) and some drawing together data from many areas of WebCAMP to support tracking at a CTSA-wide level. Nearly all WebCAMP reports include options that can be selected at the time a report is run. Many reports are available in both on-screen and Excel-downloadable formats. In addition, CTSA hubs wishing to create entirely custom reports can do so in any scripting language supported on the WebCAMP server, and then embed links to these reports within the WebCAMP menu system.

The latest addition to WebCAMP reporting capabilities are the new "Metrics and Outcomes Reports". These reports have been designed to address common cross-CTSA reporting needs. The figures to the right portray sample output from two specific Metrics and Outcomes Reports:

* **Utilization Report,** which links utilization to outcomes such as publications, and can compute the iCite Relative Citation Ratio across a subset of publications;

* **Common Metrics Report (Careers Metric),** which uses data collected in WebCAMP to generate the Careers Common Metric as part of the CTSA Program's national Common Metrics Initiative.

<p align="center">
    <img src="https://ctsc.med.cornell.edu/WebCampSiteApp/img/reporting_002.png" width="600" />
</p>

<p align="center">
    <img src="https://ctsc.med.cornell.edu/WebCampSiteApp/img/reporting_003.png" width="600" />
</p>
