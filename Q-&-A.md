**Last update info: 10/22/2021 1:31PM** 

Hi Liz,
We are running version 6.0b. Our users are reporting errors running user-defined reports. Here are a couple of the errors.
1. 'Error Executing Database Query.
[Macromedia][SQLServer JDBC Driver][SQLServer]The objects 'PROTOCOL' and 'PROTOCOL' in the FROM clause have the same exposed names. Use correlation names to distinguish them.
The error occurred in E:/WebCAMP_Prod/SourceCode/WebCAMP_Shared/UDReports/rpt_UserDefined_Run_Code.cfm: line 6268'
2. 'The column name (px) that you specified already exists in this query.
Column names must be unique.
The error occurred in E:/WebCAMP_Prod/SourceCode/WebCAMP_Shared/UDReports/rpt_UserDefined_Run_Code.cfm: line 1079'
Session timeout issue:
The other issue they brought up is that their sessions are timing out much quicker than the time they set when they login and session information, like the last page they were on, is not being saved.I would appreciate any suggestions you may have to debug these errors.Thank you so much for your time.Srividhya Asuri
University of Kentucky CCTS
http://cctswebcamp.uky.edu/SourceCode
> Hi Asuri - This sounds like a site-specific issue so I will e-mail you separately to help resolve. _Answered by Elizabeth Wood_

---
**Last update info: 10/22/2021 1:52PM**

Hi Liz, I just learned from Joe Hunt that you presented at the Evaluators’ meeting on 05/18/2021 and demonstrated some capabilities that WebCAMP has re: finding publications / grants that may result from their pilot funding. Would it be possible to upload that to this site so we can download?
Thank you! (we are running 6.1a)
> Hi Julie - I have placed the slides from that presentation in the "Recorded Webinars" folder. Not the perfect folder for them, but somewhere you can find them easily. The file is called "Presentation to Evaluators 2021 May.pdf". _Answered by Elizabeth Wood_

---
**Last update info: 04/21/2021 2:11PM**

Similarly to my earlier question, is there a way to run a PROMPTR Custom Project Report for multiple project types, rather than running each project type separately? We would like to obtain cumulative data on the T stage and phase for example. Again, we are running 6.0b Thank you!
> I think my answer to the prior question address this - let me know if not! _Answered by Elizabeth Wood_

---
**Last update info: 04/21/2021 2:08PM**

We have been running protocol application type UDRs to capture our UD data with great success - thank you for this option. This allows us to report a particular application type to governing bodies. Is there a way to run this type of report for multiple application types, however? We are interested in capturing UD data across multiple application types. We are currently using 6.0b but will transition to 6.1 in June. Thank you
> Currently, you can select "All" in the "Records to Include" page, "Application Type" field. However, there is not currently a built-in way to select a subset of application types - it is either one or all. However, in the "Records to Include" page you could use "Additional Criteria" to select a subset. For example, if you want to include all application types whose names include the word "pilot", you would type the following into "Additional Criteria":

> SACAPP_PROTOCOL.SACAPP_SETUP IN (SELECT UNIQUEFIELD FROM SACAPP_SETUP WHERE SACAPP_SETUP LIKE '%pilot%')

> Expanding on this, if you wanted to include all application types whose names containe EITHER TL1 or KL2, you could use:

> SACAPP_PROTOCOL.SACAPP_SETUP IN (SELECT UNIQUEFIELD FROM SACAPP_SETUP WHERE SACAPP_SETUP LIKE '%KL2%' OR SACAPP_SETUP LIKE '%TL1%')

> _Answered by Elizabeth Wood_

---
**Last update info: 12/26/2020 6:03AM**

Hello, When configuring a survey in PROMPTR what is the difference between including the impact statement as a part of the Project section and including the Impact Section itself where a narrative description is also requested. Is it just the length? Thank you! (We are using version 6.0b)

> The intent of these two impact statements is different. The impact statement in the Project section is intended to collect information on the expected impact of the project itself ON science, public health, etc. This corresponds to the impact field that was added to APR pilot progress reports within the past couple of years (2018 or 2019). The Impact section is intended to collect the impact of the CTSA (or your program) on the project or the PI/trainee. The original intent of this section was to collect, in a trainee's own words, how the CTSA (or your program) has impacted their career progress. The content of the Impact section does NOT flow into the pilot progress report, wherease the content of the impact statement in the Project section does. These fields are separate and distinct and are stored in different database fields. _Answered by Elizabeth Wood_

---
**Last update info: 08/22/2020 6:55AM**

We are using v6.0a. However our submenus under Utilization Tracking include only C & PT and Education. What do we need to correct in order to see the submenus Core Utilization and also Awards? Thank you 

> Each of these areas (Core Utilization and Awards) are controlled via Users and Privileges. For access to Core Tracking, you need to have "overall access" AND EITHER (a) have resource/service area-specific access to at least one core, or (b) be "Authorized for cross-Resource/Service Area administrative tasks". For Awards tracking, you need to have either read-only or read/write access to this area. _Answered by Elizabeth Wood_

---
**Last update info: 08/22/2020 6:56AM**

We are attempting to use WebCAMP more fully than previously. We have begun initiating “approvals” in ePAR in order to automatically transfer an awarded project to C & PT. Will we also need to go back and add these manually to the appropriate Award Type data?

> I may need more clarification on your question. Are you asking whether you will also need to specifically create "core service" information (via Utilization Tracking => Awards)? _Answered by Elizabeth Wood_

---
**Last update info: 08/22/2020 7:03AM**

I reviewed your How to Set Up to Track Pilot Awards video and 4 of our Award Types (2 different Award Providers) are on a rolling submission basis. 3 of them are reportable to NCATS. When auto creating Core Service Records in ePAR, how do I indicate that these are on a rolling submission (e.g. how do I fill in the start and stop dates)? What are the implications, if any, for reporting?

> Start date is mandatory and stop date is optional when you specify auto-created core service records. This means you must include a start date, even though the actual start date will vary across approved awards. Your site's SOP should include editing the auto-created record to correct the start date, once actual start date is known. The issue you describe suggests that an additional WebCAMP feature might be useful. Would it be helpful to your site if an option was provided to set start date to the date of approval? Or conversely, to prompt the approver for award start and end dates at the time of approval (while auto-created core service records are being set up)? Or is start date not known at the time of approval? Having a non-blank start date is a WebCAMP "business rule" for core service records, so SOMETHING must be written to the record when it is created. _Answered by Elizabeth Woods_

---
**Last update info: 08/22/2020 7:05AM**

In WebCAMP, or perhaps at Cornell, what is the different between a pilot award and seed funding when setting up award types and providers? 

> The distinction relates mainly to common metrics reporting and CTSA Annual Reporting. Only awards specified as "pilot" are included in WebCAMP's Common Metrics Report. Both Pilot and Seed Funding are included in CTSA Annual Reporting. _Answered by Elizabeth Woods_

---
**Last update info: 08/22/2020 7:18AM**

Related to our previous question on importing for PROMPTR. In 2021 we are considering importing all our (2008 -) projects so that all award data is stored in WebCAMP. Will this conflict with any projects we already imported for use in PROMPTR or do we eliminate those? 

> If you import a project whose project ID matches a record already in WebCAMP, the WebCAMP record will be updated as follows: (1) any fields that are blank in the existing WebCAMP record will be populated with non-blank data in the import file; (2) any fields that are NON-BLANK in the existing WebCAMP record will NOT be updated. Thus, it is fine to include records previously imported, as long as you have a well-defined project ID for each record so that the import routine can recognize when a record already exists (and therefore avoid duplicating it). _Answered by Elizabeth Woods_

---
**Last update info: 08/22/2020 7:15AM**

We are planning to use the import projects/protocols function in WebCAMP so that ~ 300 older projects not added via ePAR will be available in C & PT to use in PROMPTR. The goal is to have all of our ~600 surveys run through WebCAMP now. In the ePAR video it mentioned we may also need to upload data via the import investigators tool the import resource utilization record. Is that correct for our purposes? 

> The "import investigators" tool will allow you to include a broader set of demographic information on investigators and will also allow you to link not only PIs (as can be done with the "Import Projects" tool) but also co-PIs and co-investigators (or primary and secondary mentors for training projects) to protocols. Thus, to achieve full data for a project, you will probably want to use both tools. With respect to resource utilization records, I recommend importing these as well. Without resource utilization, WebCAMP will not be able to identify which projects received which resources (e.g., pilot awards or education awards). Much of WebCAMP is driven by records of resource utilization. _Answered by Elizabeth Wood_

---
**Last update info: 08/22/2020 7:10AM**

I reviewed your How to Set Up to Track Pilot Awards video and we are planning to use your PAIRS tool as we prepare for our annual reporting. This is an extremely useful tool and I’m sure it was a very complex tool to build. Any plans to add not only an non-PHS capability but an ORCID-ID search capability as well? Thank you. 

> These are great ideas. I will need to check on whether ORCID is available within the ExPORTER data used for these searches. With respect to non-PHS grants, data similar to ExPORTER are now available a many types of non-PHS FEDERAL grants, and we are pursuing similar functionality for those. Foundation and private grants are much more challenging, as there are so many of these. However, we will explore that area once non-PHS federal grants searches have been developed. _Answered by Elizabeth Wood_

---
**Last update info: 08/14/2020 9:07AM**

We are running WebCAMP 6.0 and need to upgrade our Coldfusion version. Our IT department has recommended that Coldfusion 2016 Standard version would be appropriate for our upgrade. Could you confirm this would be sufficient for us? Thank you.

> Yes, ColdFusion version 2016 is fine, and the standard version is fine. _Answered by Elizabeth Wood_

---
**Last update info: 08/14/2020 9:07AM**

When deleting text in the PROMPTR field “investigator synonym” I can delete the text. I then save the changes (so that there is nothing in that field) but the changes do not save. The field reverts back to include the previous text. Do I need to c 

> The "Investigator Synonym" field must have a value. The value is substituted anywhere the survey respondent is referenced in text within the survey. By design, if you blank out this field it will be replaced with the string "survey respondent". However, you should be able to modify the value to a preferred string (e.g., "inestigator", "PI", "trainee") as appropriate for the specific survey. _Answered by Elizabeth Wood_

---
**Last update info: 08/03/2020 1:29PM**

We will be using 6.0a for a new type of funding request. Applications will sent to 1 of 8 different standing review teams depending on content. I need the name of the review team to show up in PROMPTR. Do I enter as a user defined field in ePAR or 

> The review team name can be added as a user-defined field in ePAR, which will allow you to record it in a manner that will carry over to the "permanent record" (approved protocol record in PROTOCOL table) after approval. However, I'm not clear on how you would like to use the name of the review team in PROMPTR. Can you clarify? _Answered by Elizabeth Wood_

---
**Last update info: 07/30/2020 5:29PM**

As a suggestion, during the next webinar could you include a brief summary of how the satisfaction survey option works? Thanks! 

> Yes, absolutely. However, the PROMPTR Satisfaction Page is being officially released in version 6.0b. If this section is appearing in your PROMPTR configuration page, that may be because you are not using the latest build of v.6.0 or 6.0a. In the current build of both of these versions, it should not be visible (as the section was still a work-in-progress at the time of release of each of these versions). _Answered by Elizabeth Wood_

---
**Last update info: 07/30/2020 5:23PM**

We are using 6.0a. In PROMPTR I have modified the impact page instructions and checked 'omit buildt in instructions' I still see the built in instructions though. Thoughts on where else to change? 

> You have found a bug in versions 6.0 and 6.0a. This is being fixed as a post-release update to both versions. If you would like to patch your site's code, this can be done by using a text editor to edit SourceCode/WebCAMP_ProgressReports/NoLogin/MainPageImpact.cfm and changing the word "OmitInvestigatorInstructions" to "OmitImpactInstructions", which appears once within this file. _Answered by Elizabeth Wood_

---
**Last update info: 07/28/2020 3:47PM**

We are using WebCAMP 6.0a and have a couple of application types that have review committees (& paths & meetings) set up but now have to cancel completely the funding opportunity. What is the proper procedure to cancel that completely in WebCAMP? 

> The most important aspect of this is to disable the application type and any associated NOI. In application type setup (General Options), you can uncheck the "enabled" checkbox and set the end date to a date in the past. (Setting end date to start date is recommended if the application type was never actually used.) If there is an associated NOI, you should also set its end date to a past date (or to be the same as its start date). Was the application type ever used (i.e., are there associated applications that have been begun or submitted)? Any applications begun but not submitted can be inactivated. Any applications submitted by never reviewed can be cancelled. This can all be done via the "Current/Past Applications" link by an application review coordinator or someone with read/write global administrative rights in ePAR. _Answered by Elizabeth Wood_

---
**Last update info: 07/26/2020 7:55AM**

We are using 6.0a but do not use the review committee function in order to have the review date and award date on reports? . Is it best to create a review cmmittee anyway so that we can enter 

> In order for ePAR to recognize application approval, review committees must exist, and each application must have a review path specified (consisting of at least one committee). An application is considered fully approved when there is a review outcome of "Approved" (on Composite Review page) for each committee within the review path. Once this is the case, and the "Finalize and notify PI" link has been used, ePAR will automatically transfer information from the approved application over the Census and Protocol Tracking, and will record an approval date in the permanent record in Census and Protocol Tracking. The date will default to the current date at the time of approval, but can be changed by modifying the approval date on the Composite Review page. When a change to approval date is made to Approval Date in the composite review page, this will cause the approval date in the permanent record to be automatically updated. Can you clarify which report you are viewing, where you wish to include review date and award date? _Answered by Elizabeth Wood_

---
**Last update info: 07/26/2020 7:43AM**

We are using 6.0 but do not use the review committee function. I can no longer transfer individual awardee projects into C & PT - is that best done now by adding them within C & PT? 

> It looks as if in version 6.0, the link previously labelled "Transfer to Census" has been re-labelled "Update Permanent Record". This labelling is misleading in the event that the permanent record does not yet exist. In version 6.0b, the labelling will change to "Create Permanent Record". Thank you for pointing out this issue, which may cause confusion. _Answered by Elizabeth Wood_

---
**Last update info: 07/26/2020 7:31AM**

We are using 6.0a and I want to designate a staff person as a review coordinator. I have searched the review committee, reviewer, application type set up and user options and can't find it. Where is this found? Thank you!

> Application type-specific review coordinators are specified in ePAR's Application Type Setup on the "Review Options" page. You can specify any number of application review coordinators per application type. _Answered by Elizabeth Wood_

---
**Last update info: 03/24/2020 3:55PM**

How do you delete a user from within the application (without issuing sql commands)?

> Because of its audit trail which links changes to user records, WebCAMP does not permit the deletion of users (and it is also not recommended using SQL). If you need to delete a user because it represents a duplicate record, you can do that by merging the record with the duplicate. This can be done within the "Code Tables" option in the WebCAMP "Data Setup" menu. You can also disable logins for a user by unchecking the "Enabled" checkbox in System Setup => Users and Privileges. _Answered by Elizabeth Wood_

---
**Last update info: 01/02/2020 8:50AM**

when will WebCAMP 6 be available 

> WebCAMP 6 went live at Weill Cornell this past Monday (the 30th). Overall, the roll-out has gone very smoothly - just one or two glitches that needed to be worked out. I will be on vacation next week. I expect to make WebCAMP 6 available to the national community the week I return (sometime between Monday, January 13 and Friday, January 17). _Answered by Elizabeth Wood_




