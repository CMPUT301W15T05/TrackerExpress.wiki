Expense Claims

US01.04.01
As a claimant, I want to edit an expense claim while changes are allowed.

US01.05.01
As a claimant, I want to delete an expense claim while changes are allowed.

US02.01.01
As a claimant, I want to list all my expense claims, showing for each claim: the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amounts.

US03.03.01
As a claimant, I want to filter the list of expense claims by tags, to show only those claims that have at least one tag matching any of a given set of one or more filter tags.

Expense Items Listing

US04.01.01
As a claimant, I want to make one or more expense items for an expense claim, each of which has a date the expense was incurred, a category, a textual description, amount spent, and unit of currency.

US05.01.01
As a claimant, I want to list all the expense items for a claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, and incompleteness indicator.

Expense Item 

US06.01.01
As a claimant, I want to optionally take a single photograph of a receipt and attach the photograph to an editable expense item, so that there is supporting documentation for the expense item in case the physical receipt is lost.

US06.02.01
As a claimant, I want to view any attached photographic receipt for an expense item.

US06.03.01
As a claimant, I want to delete any attached photographic receipt on an editable expense item, so that unclear images can be re-taken.

US06.04.01
As a sysadmin, I want each receipt image file to be under 65536 bytes in size.

Expense Claim/Statuses

US07.01.01
As a claimant, I want to submit an expense claim for approval, denoting the claim status as submitted, with no further changes allowed by me to the claim information (except the tags).

US07.04.01
As a claimant, I want a submitted expense claim that was approved to be denoted by a claim status of approved, with no further changes allowed by me to the claim information (except the tags).

US07.05.01
As a claimant, I want to see the name of the approver and any comment(s) from the approver on a returned or approved claim.

Expense Claims / Approval

US08.01.01
As an approver, I want to view a list of all the expense claims that were submitted for approval, which have their claim status as submitted, showing for each claim: the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name.

US08.02.01
As an approver, I want the list of submitted expense claims to be sorted by starting date of travel, in order from oldest to most recent, so that older claims are considered first.

US08.03.01
As an approver, I want to view all the details of a submitted expense claim.

US08.04.01
As an approver, I want to list all the expense items for a submitted claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, and whether there is a photographic receipt.

US08.05.01
As an approver, I want to view any attached photographic receipt for an expense item.

US08.06.01
As an approver, I want to add a comment to a submitted expense claim, so that I can explain why the claim was returned or provide accounting details for a payment.

US08.07.01
As an approver, I want to return a submitted expense claim that was not approved, denoting the claim status as returned and setting my name as the approver for the expense claim.

US08.08.01
As an approver, I want to approve a submitted expense claim that was approved, denoting the claim status as approved and setting my name as the approver for the expense claim.

US08.09.01 added 2015-02-12
As an approver, I want to ensure I cannot return or approve an expense claim for which I am the claimant.

Expense Claims / Offline

US09.01.01
As a claimant, I want to make and work on expense claims and items while offline, and push application and expense information online once I get connectivity.