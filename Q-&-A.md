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

