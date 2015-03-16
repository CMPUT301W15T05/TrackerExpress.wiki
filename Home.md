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

MainActivity:

* TagList Tab: Update ListView when adding 
* TagList Tab: Stop same named tags from being entered
* ClaimList Tab: Stop same named claims from being entered
* ClaimList Tab: Filter ClaimList based on Tags that are selected() [ Get tags from TagController and compare them to the Claim's ArrayList<Tag> ]


Tests to Do:
* Create a full claim filling in all the fields (From MainActivity would be convinient [requires intent]) [Covers a lot of use cases]
* Create a full expense filling in all the fields (From ViewClaim would be convinient [requires intent]) [Covers a lot of use cases]
* Add claims and look at list (perhaps w/ controller)
* Claim Controller Test ( similar to TagController )
* Incompleteness indicators of Claim
* Incompleteness indicators of Expense
* Test Login (i.e. Can it be done?)
* Test Create Account (i.e. Can it be done?)
