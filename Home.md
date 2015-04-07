Group Five Tracker Express Wiki
---

**NOTICE**: Currently I'm moving user stories around in the wiki -Jesse

Classes:
* Claim
* Expense
* Tag
* User
* Receipt

uml,activity pics: http://imgur.com/qmaOErW,zgrOEGd#0  
http://imgur.com/qmaOErW,zgrOEGd#1


Roles:
* Parash: MainActivity, controllers
* Peter: Controllers, Filemanager, tagsTab
* Rishi: EditExpenseActivity, new logo
* Randy: Controllers
* Sean: Controllers
* Jesse: LoginActivity, CreateAccountActivity, ViewClaimActivity

**TODO:**

US01.07.01 **(DONE: JESSE)**
As a claimant, I want to attach a geolocation to a destination. (Crashing on mine when attempt to do this)

US02.02.01 **(DONE: SEAN)**
As a claimant, I want the list of expense claims to be sorted by starting date of travel, in order from most recent to oldest, so that ongoing or recent travel expenses are quickly accessible.
(We have it backwords)

US02.03.01 added 2015-03-23 
As a claimant, I want the list of expense claims to have each claim color code by the distance of its first destination geolocation to my home geolocation, so that claims for distant travel can be distinguished from claims for nearby travel. (Might be implemented but location crashes)

US04.09.01 added 2015-03-23 **(DONE:SEAN)**
As a claimant, I want to optionally attach a geolocation to an editable expense item, so I can record where an expense was incurred.

US05.01.01 updated 2015-03-23 **(DONE:SEAN)**
As a claimant, I want to list all the expense items for a claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, **whether there is an attached geolocation**, and incompleteness indicator.

US06.02.01 
As a claimant, I want to view any attached photographic receipt for an expense item. 
(Can't view photo without going to edit Expense, not sure if this is an issue)

US06.03.01 **(DONE: RANDY)**
As a claimant, I want to delete any attached photographic receipt on an editable expense item, so that unclear images can be re-taken.
(Can't delete photo without taking new one (not sure if this is an issue)

US06.04.01
As a sysadmin, I want each receipt image file to be under 65536 bytes in size.

US07.01.01 **(DONE: SEAN)**
As a claimant, I want to submit an expense claim for approval, denoting the claim status as submitted, with no further changes allowed by me to the claim information **(except the tags)**.

US07.02.01 **(DONE: PARASH)**
As a claimant, I want a visual warning when trying to submit an expense claim when there are fields with missing values or there are any incompleteness indicators on the expense items.

US07.03.01 
As a claimant, I want a submitted expense claim that was not approved to be denoted by a claim status of returned, with further changes allowed by me to the claim information.

US07.04.01 **(DONE: SEAN)**
As a claimant, I want a submitted expense claim that was approved to be denoted by a claim status of approved, with no further changes allowed by me to the claim information (except the tags).

US07.05.01 updated 2015-03-28
As a claimant, I want to see the name of the approver and any a list of all comment(s) from the approver, ordered by most recent first, on a returned or approved claim.

US08.02.01 **(DONE:SEAN)**
As an approver, I want the list of submitted expense claims to be sorted by starting date of travel, in order from oldest to most recent, so that older claims are considered first.
(We have it backwords)

US08.05.01 **(DONE:RISHI)**
As an approver, I want to view any attached photographic receipt for an expense item.

US08.09.01 added 2015-02-12
As an approver, I want to ensure I cannot return or approve an expense claim for which I am the claimant.
(I think we have this but is finicky with some of the bugs we have. Double check later)

US09.01.01
As a claimant, I want to make and work on expense claims and items while offline, and push application and expense information online once I get connectivity.
(Need to thoroughly test this)

US10.01.01 added 2015-03-23
As a claimant, I want to set my home geolocation.

US10.03.01 added 2015-03-23 
As a claimant, I want to view any set or attached geolocation using a map.

*Other Possible TODOs:*

* Ensure Startdate before Enddate - **DONE: SEAN**
* Get rid of checkbox for edit claim tags - **DONE: RANDY**
* Update Gantt (including next iteration)
* UML (Does someone know how to use a UML Generator?) - this includes non-trivial scenario documentation
* TEST CASES!!!!!!
* Refactoring
* Power Use
* Reuse Statement (make sure it includes Google API stuff and stack overflow references)
* Demo Video and Presentation prep

* Get login working
* Toast user when trying to do internet stuff while disconnected
* Append comments, instead of overwriting **(SHOULD BE DONE: SEAN)**

Tests to Do:
* Create a full claim filling in all the fields (From MainActivity would be convinient [requires intent]) [Covers a lot of use cases]
* Create a full expense filling in all the fields (From ViewClaim would be convinient [requires intent]) [Covers a lot of use cases]
* Add claims and look at list (perhaps w/ controller)
* Incompleteness indicators of Claim
* Incompleteness indicators of Expense
* Test Login (i.e. Can it be done?)
* Test Create Account (i.e. Can it be done?)