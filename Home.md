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

TODO:

US01.07.01 added 2015-03-23
As a claimant, I want to attach a geolocation to a destination. (Crashing on mine when attempt to do this)

US02.03.01 added 2015-03-23
As a claimant, I want the list of expense claims to have each claim color code by the distance of its first destination geolocation to my home geolocation, so that claims for distant travel can be distinguished from claims for nearby travel. (Might be implemented but location crashes)

US04.09.01 added 2015-03-23
As a claimant, I want to optionally attach a geolocation to an editable expense item, so I can record where an expense was incurred.

US05.01.01 updated 2015-03-23
As a claimant, I want to list all the expense items for a claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, **whether there is an attached geolocation**, and incompleteness indicator.




Tests to Do:
* Create a full claim filling in all the fields (From MainActivity would be convinient [requires intent]) [Covers a lot of use cases]
* Create a full expense filling in all the fields (From ViewClaim would be convinient [requires intent]) [Covers a lot of use cases]
* Add claims and look at list (perhaps w/ controller)
* Incompleteness indicators of Claim
* Incompleteness indicators of Expense
* Test Login (i.e. Can it be done?)
* Test Create Account (i.e. Can it be done?)
