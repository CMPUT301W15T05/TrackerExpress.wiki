Overview
---
 | Use Case | [User Stories](https://eclass.srv.ualberta.ca/mod/page/view.php?id=1356643 "Project Problem Description")
--- | --- | ---  
1 | [Create claim][use case 1] | 1.1, 1.2
2 | [Edit claim][use case 2] | 1.3, 1.4, 2.1, 2.2
3 | [Delete claim][use case 3] | 1.5
4 | [Edit returned claim][use case 4] | 7.3
4x | [View comments and approver name on approved/returned claim][use case 4x] | 7.4, 7.5
5 | [Submit claim][use case 5] | 7.1, 7.2
5x | [Flag claim as incomplete][use case 5x] | 4.4
6 | [Add expense item][use case 6] | 4.1 - 4.3
7 | [Edit expense item][use case 7] | 4.5, 4.6, 5.1
8 | [Delete expense item][use case 8] | 4.7
9 | [Return/deny claim][use case 9] | 8.7
10 | [Add a picture of receipt][use case 10] | 6.117
11 | [Change picture of receipt][use case 11] | 6.2
12 | [Delete picture of receipt][use case 12] | 6.3
13 | [Create tag][use case 13] | 3.1
14 | [Search by tag][use case 14] | 3.2, 3.3
15 | [Rename tag][use case 15] | 3.2
16 | [Delete tag][use case 16] | 3.2
17 | [Approve claim][use case 17] | 8.1 - 8.6, 8.8
18 | [Create Account with Location][use case 18] |  10.1
19 | [Add Location][use case 19] | 10.2
20 | [View Location][use case 20] | 10.3
 | Unassigned user stories | 1.6, 4.8, 6.4, 9.1

**Who's doing each case:**  
Randy: 1 2 3  
Jesse: 4 5 6 17  
Parash: 7 8 9  
Sean: 10 11 12  
Peter: 13 14 15 16 

Use Cases
---

####*Use Case 1:* Create Claim
[use case 1]: #use-case-1-creat-claim

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/MainActivityTest

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant creates a new claim| |
|*Trigger* | Claimant Presses 'Create Claim' Option||
|*Precondition*| Claimant must be logged into his/her account||
|*Postcondition*| New claim is added into claim list ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays list of Claims| |
|2| | Claimant clicks 'Create Claim' Option|
|3| System opens up new claim activity with edittexts, each edittext has hints on what to put in it| |
|4| | Claimant enters the claim information and press 'save' option|
|Exception 1| Claimant presses 'back' button on the phone| |
|1.1| Return to step 1 | |
|5| System opens up view claim activity screen with list view of expenses of the respective claim| |

####*Use Case 2:* Edit Claim
[use case 2]: #use-case-2-edit-claim

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/MainActivityTest

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant edits an existing expense claim| |
|*Trigger* | Claimant Presses 'Edit claim' Option||
|*Precondition*| Claim exists/created already (it is shown in the claims listview)||
|*Postcondition*| Claim is changed to user's desire ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays list of Claims| |
|2| | Claimant clicks Claim that they wish to edit|
|3| System displays a drop down menu containing 'Edit','Delete', and other options| |
|4| | Claimant presses the 'Edit' button|
|5| System opens up edit claim screen with claim details already in editable fields along with a 'Save' and 'Cancel' button | |
|6| | Claimant edits fields to their desire and presses 'Save' button |
|7| System opens up screen with list of claims, with claim updated by the order of date of travel| |
|Exception 1| Claim status is either *Submitted* or *Approved*
|1.1| Only the tags for the claim can be edited; the other fields are grayed out and cannot be edited
|Exception 2| Claimant presses 'Cancel' button | |
|2.1| Return to step 1 | |

####*Use Case 3:* Delete claim
[use case 3]: #use-case-3-delete-claim

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/MainActivityTest

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant||
| *Goal*| Claimant deletes an existing claim||
|*Trigger* | Claimant Presses 'Delete Claim' Option||
|*Precondition*| Claim exists/created already (it is shown in the claims list view), status is IN_PROGRESS||
|*Postcondition*| Claim is deleted (listview no longer displays the claim) ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays list of Claims| |
|2| | Claimant clicks the Claim that they wish to delete|
|3| System displays a drop down menu containing Edit, Delete, and other options| |
|4| | Claimant click on the Delete button|
|5| System opens pop up dialog with 'cancel' and 'Ok' option| |
|6| | Claimant presses 'Ok' option |
|Exception 1| Claimant presses 'Cancel' button | |
|1.1| Return to step 1 | |
|7| System opens up screen with list of Claims, with claim list updated | |

####*Use Case 4:* Edit Returned Claim
[use case 4]: #use-case-4-edit-returned-claim

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant edits a returned expense claim| |
|*Trigger* | Claimant Presses *Edit* Option||
|*Precondition*| Claim has been returned ||
|*Postcondition*| Claim is changed and ready to be resubmitted ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays list of Claims| |
|2| | Claimant clicks the returned Claim that they wish to edit|
|3| System displays a drop down menu containing *Edit* and other buttons| |
|4| | Claimant presses the *Edit* button|
|5| System opens up screen with claim details already in editable fields along with a *Save* and *Cancel*button| |
|6| | Claimant changes necessary fields and presses *Save* button | 
|7| System goes back to list of claims screen, with edited claim updated | |
|Exception 1| Claimant presses 'Cancel' button | |
|1.1| Return to step 1 | |

####*Use Case 4x:* View Comments and Approver Name on Approved/Returned Claim
[use case 4x]: #use-case-4x-view-comments-and-approver-name-on-approvedreturned-claim

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors* | Claimant | |
| *Goal* | Claimant views the comments and approver name left on a returned or approved claim | |
| *Trigger* | Claimant Presses *View Comments* Option ||
| *Precondition* | Claim has comments ||
| *Postcondition* | Claimant knows who returned/approved their claim and why ||
| *Basic Flow* | *System Responsibility* | *User Intention (Claimant)* |
|1| System displays list of Claims | |
|2| | Claimant clicks the returned or approved claim that they wish to know about  and selects *View*|
|3| System displays details of the claim | |
|4| | Claimant presses the *View Comments* button |
|5| System displays the comments left by the approver and the approver's name along with a *Done* button in a popup | |
|6| | Claimant presses *Done* |
|7| System closes popup and goes back to claim detail screen | |

####*Use Case 5:* Submit Claim
[use case 5]: #use-case-5-submit-claim

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant submits an expense claim| |
|*Trigger* | Claimant presses *Submit* option||
|*Precondition*| Claim to be submitted has a status of In Progress or Returned ||
|*Postcondition*| Claim is submitted ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays list of claims| |
|2| | Claimant long-clicks the claim that they wish to submit |
|3| System displays a drop down menu containing *Edit*, *Delete*, and *Submit* buttons | |
|4| | Claimant presses *Submit* button |
|5| System asks claimant to confirm that they want to submit, displaying *Cancel* and *Submit* options | | 
|Exception 1| Claim has missing fields or incomplete expenses | |
|1.1| System asks claimant to confirm that they want to submit, also warning them that the claim is incomplete | |
|6| | Claimant presses *Submit* |
|Exception 2| Claimant presses *Cancel* | |
|2.1| System returns to the claim's details tab | |
|7| System returns to the claim's details tab, and status of the claim is seen as submitted. The claim is sent to the approvers to be approved

####*Use Case 5x:* Flag Claim as Incomplete
[use case 5x]: #use-case-5x-flag-expense-as-incomplete

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant flags an expense item as incomplete | |
|*Trigger* | Claimant presses *Flag Incomplete* option ||
|*Precondition*| Claim has already been created and has an expense ||
|*Postcondition*| Expense is flagged as incomplete ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1| System displays list of claims| |
|2| | Claimant clicks the claim that they wish to flag |
|3| System displays a drop down menu containing *view* and other buttons | |
|4| | Claimant presses *View* button |
|5| System displays the claim details| | 
|6| | Claimant navigates to Expense tab and selects the expense |
|7| System displays a drop down menu containing *edit expense* and other buttons | |
|8| |Claimant selects *edit expense*|
|9| System opens edit expense activity | |
|10| |Claimant checks *incompleteness indicator* check box and clicks save|
|11| System flags expense as incomplete and returns to expense list view ||
|Exception 1| Claimant presses *Cancel* option | |
|1.1| System returns to the list of claims screen | |

####*Use Case 6:* Add Expense Item
[use case 6]: #use-case-6-add-expense-item

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/ExpenseTest

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant adds an existing expense item to a claim| |
|*Trigger* | Claimant Presses *Add Expense* Option||
|*Precondition*| Claim to add expense to exists ||
|*Postcondition*| Expense item added to claim ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays list of claims| |
|2| | Claimant selects claim that they wish to add expense to |
|3| System displays dropdown menu containing "add expense" | |
|4| | Claimant presses *Add Expense* option |
|5| System opens up screen with editable fields along with a 'Save' and 'Cancel' button | |
|6| | Claimant adds information to fields and presses 'Save' button |
|7| System returns to list of claims, with the new expense added | |
|Exception 1| Claimant presses 'Cancel' button | |
|1.1| Return to step 1 | |

####*Use Case 7:* Edit Expense Item
[use case 7]: #use-case-7-edit-expense-item

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/ViewClaimActivityTest

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant edits an existing expense item| |
|*Trigger* | Claimant Presses 'Edit Expense' Option||
|*Precondition*| Expense exists prior (implies Claim that expense is attached to exists as well) ||
|*Postcondition*| Expense item is changed to user's desire ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays list of Claims| |
|2| | Claimant clicks Claim that contains the expense they wish to edit|
|3| System displays dropdown menu including "view"||
|4| |Claimant clicks on "view"|
|5| System goes to view claim activity||
|6| |Claimant navigates to expense tab and selects desired expense|
|7| System opens up menu with 'Edit Expense' and 'Delete Expense' options | |
|8| | Claimant presses 'Edit Expense' option |
|9| System opens up screen with expense details already in editable fields along with a 'Save' and 'Cancel' button | |
|10| | Claimant edits fields to their desire and presses 'Save' button |
|Exception 1| Claimant presses 'Cancel' button | |
|1.1| Return to step 5 | |
|1.2| System opens up screen with list of expenses of the respective claim, with expense updated | |

####*Use Case 8:* Delete Expense Item
[use case 8]: #use-case-8-delete-expense-item

JUnit Test: 
 UI Test: TrackerExpress/TrackerExpressTestTest/src/ViewClaimActivityTest
 Model Test: TrackerExpress/TrackerExpressTestTest/src/ExpenseTest

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant edits an existing expense item| |
|*Trigger* | Claimant Presses 'Delete Expense' Option||
|*Precondition*| Expense exists prior (implies Claim that expense is attached to exists as well) ||
|*Postcondition*| Expense item is deleted ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays list of Claims| |
|2| | Claimant clicks Claim that contains the expense they wish to delete|
|3| System lays out list of expenses of claim | |
|4| | Claimant long presses expense they wish to edit|
|5| System opens up menu with 'Edit Expense' and 'Delete Expense' options | |
|6| | Claimant presses 'Delete Expense' option |
|7| System asks if the user is sure they want to delete the expense along with showing 'Yes' and 'No' buttons ||
|8| | Claimant presses 'Yes' button |
|Exception 1| Claimant presses 'No' button | |
|1.1| Return to step 3 | |
|9| System opens up screen with list of expenses of the respective claim, with the deleted expense gone | |

####*Use Case 9:* Return Claim
[use case 9]: #use-case-9-return-claim

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/MainActivityTest

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Approver| |
| *Goal*| Approver returns a claim| |
|*Trigger* | Approver presses the 'Return Claim' button ||
|*Precondition*| A Claimant has sent Approver a Claim ||
|*Postcondition*| Claim is marked as returned ||
|*Basic Flow*| *System Responsibility*| *User Intention (Approver)*|
|1| System displays list of Submitted Claims| |
|2| | Approver clicks claim they wish to view |
|3| System shows dropdown with options 'Return Claim','Approve Claim', and 'View Claim' button | |
|4| | Approver presses the 'Return Claim' button, and then places his/her comments in the comment box that appears in a popup |
|Exception 1| Approver does not fill in comment box | |
|1.1| System displays "Comment Required"||
|1.2| Go to step 3 | |
|5| System returns to list of Submitted Claims with recently returned claim marked as returned, so it cannot be sent to claimant again. The claim is sent to the claimant | |

####*Use Case 10:* Add Receipt to Expense Item
[use case 10]: #use-case-10-add-receipt-to-expense-item

JUnit Test: TrackerExpress/TrackerExpressTest/src/ReceiptTest

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant adds Receipt to Expense Item| |
|*Trigger* | Claimant Presses 'Add Receipt' Button||
|*Precondition*| Expense Created, Claimant has Phone with camera, has Receipt||
|*Postcondition*|Receipt is added to the Expense item||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System opens Camera View| |
|2| | Claimant takes picture of receipt|
|3| System shows picture of receipt| |
|4| | Claimant selects button 'Save Receipt'|
|5| System returns to Expense item with receipt added, button now says 'Edit Receipt', added button named 'Delete Receipt'| |
|Exception 1| Picture too large| |
|1.1| Display Error||
|1.2| Return to step 1||
|Exception 2| Claimant presses 'Cancel'||
|2.1| System closes Camera and returns to Expense View||

Test Cases: 10.1

####*Use Case 11:* Change Receipt in Expense Item
[use case 11]: #use-case-11-change-receipt-in-expense-item

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/ReceiptTest

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant changes Receipt in Expense Item| |
|*Trigger* | Claimant Presses 'Edit Receipt' Button||
|*Precondition*| Expense Created and has Receipt, Phone has camera, Claimant has receipt||
|*Postcondition*|Expense Item's receipt is changed||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System opens Camera View| |
|2| | Claimant takes picture of receipt|
|3| System shows picture of receipt| |
|4| | Claimant selects button 'Save Receipt'|
|5| System returns to Expense item with receipt added| |
|Exception 1| Picture too large| |
|1.1| Display Error||
|1.2| Return to step 1||
|Exception 2| Claimant presses 'Cancel'||
|2.1| System closes Camera and returns to Expense View||

Test Case 11.1

####*Use Case 12:* Delete Receipt from Expense Item
[use case 12]: #use-case-12-delete-receipt-from-expense-item

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/ReceiptTest

 | | |
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant deletes Receipt from Expense Item| |
|*Trigger* | Claimant Presses 'Delete Receipt' Button||
|*Precondition*| Expense Created and has Receipt||
|*Postcondition*|Expense Item's receipt is deleted||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1| System prompts for confirmation of delete||
|2| |Claimant presses 'OK'|
|3| System removes receipt from Expense Item view ||
|4| System removes 'Delete Receipt" button||
|5| System changes 'Edit Receipt' To 'Add Receipt'||
|Exception 1| Claimant presses 'Cancel'| |
|1.1| Return to Expense Item view||



####*Use Case 13:* Create Tag
[use case 13]: #use-case-13-create-tag

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/MainActivityTest

 | | |
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant creates a tag| |
|*Trigger* | Claimant Presses the 'New Tag' Button||
|*Precondition*| None||
|*Postcondition*| A tag now exists||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1| A window pops up, with an EditText view and a button||
|2| |Claimant enters some text|
|3| |Presses "OK"|
|4| Window disappears||
|5| Tags list is updated with new tag||
|Exception 1| |Claimant touches outside of window |
|1.1| System closes window without adding tag||



####*Use Case 14:* Search by tag
[use case 14]: #use-case-14-search-by-tag

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/MainActivityTest

 | | |
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant filters by a tag| |
|*Trigger* | Claimant checks the box next to a tag||
|*Precondition*| Tag exists, and there is one claim with the tag and one without||
|*Postcondition*| Just the one with the tag is visible||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1| Check box becomes checked||
|2| | Claimant goes to "My Claims" tab|
|3| The claims list contains just the correct claim| |



####*Use Case 15:* Rename Tag
[use case 15]: #use-case-15-rename-tag

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/MainActivityTest

 | | |
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant renames a tag| |
|*Trigger* | Claimant long touches a tag||
|*Precondition*| Tag exists||
|*Postcondition*| Tag is renamed||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1| A context menu appears with a "Rename" button||
|2| | Claimant presses that button|
|3| A window pops up, with an EditText view and a button||
|4| |Claimant enters some text|
|5| |Presses "OK"|
|6| Window disappears||
|7| Tag has been renamed||
|Exception 1| |Claimant touches outside of window |
|1.1| System closes window without renaming tag||


####*Use Case 16:* Delete Tag
[use case 16]: #use-case-16-delete-tag

JUnit Test: TrackerExpress/TrackerExpressTestTest/src/MainActivityTest

 | | |
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant deletes a tag| |
|*Trigger* | Claimant long touches a tag||
|*Precondition*| Tag exists||
|*Postcondition*| Tag is deleted||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1| A context menu appears with a "Delete" button||
|2| | Claimant presses that button|
|3| Window closes||
|4| Tag is gone||


####*Use Case 17:* Approve Claim
[use case 17]: #use-case-17-approve-claim

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Approver| |
| *Goal*| Approver approves a claim| |
|*Trigger* | Approver presses the 'Approve Claim' button ||
|*Precondition*| A Claimant has sent Approver a Claim ||
|*Postcondition*| Claim is marked as approved ||
|*Basic Flow*| *System Responsibility* | *User Intention (Approver)*|
|1| System displays list of Submitted Claims| |
|2| | Approver clicks claim they wish to view |
|3| System shows screen with the claim's details, a comment box, a 'Return Claim' button and a 'Approve Claim' button | |
|4| | Approver reads over claim and its expenses, then places comments in the comment box, and then presses the 'Approve Claim' button |
|Exception 1| Approver does not fill in comment box | |
|1.1| System asks if approver is sure they want leave the comment box blank and displays 'Yes' and 'No' buttons ||
|1.2| |Approver selects 'Yes' |
|1.3| Go to step 5 | |
|1.4| |Approver selects 'No' |
|1.5| Go to step 3 | |
|5| System returns to list of Submitted Claims with recently approved claim marked as approved, so it will not be re-sent to claimant. Claim is sent to claimant | |

####*Use Case 18:* Create Account with Location
[use case 18]: #use-case-18-create-account-with-location

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant creates a new account| |
|*Trigger* | Claimant presses Create Account||
|*Precondition*| Claimant has email, password in mind||
|*Postcondition*| Claimant receives new account ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays Create Account Activity| |
|2| | Claimant enters in account info and clicks ok|
|3| System prompts to input home location | |
|4| | Claimant selects ok|
|5| System opens map activity (See Use Case 19)| |
|6| |User selects location (See Use Case 19)| 
|7| System Creates account| |
|Exception 1| Password or email invalid| |
|1.1| Display error and return to step 2 | |
|Exception 2| Email already exists| |
|2.1| Display error and return to step2 | |

####*Use Case 19:* Add Location
[use case 19]: #use-case-19-add-location

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant selects a geolocation from map| |
|*Trigger* | Claimant chooses to add location (eg. from expense)||
|*Precondition*| Claimant has location in mind, App has connectivity||
|*Postcondition*| Claimant receives location ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays Map with search bar| |
|2||Claimant searches for location by name|
|3|System displays search result by going to location on map||
|4||Claimant selects exact location on map|
|5|System prompts for confirmation||
|6||Claimant confirms location|

####*Use Case 20:* Add Location
[use case 20]: #use-case-20-add-location

 | | | 
| ------------|:---------------|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant selects a geolocation from map| |
|*Trigger* | Claimant chooses to add location (eg. from expense)||
|*Precondition*| Claimant has location in mind, App has connectivity||
|*Postcondition*| Claimant receives location ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays Map with search bar| |
|2||Claimant searches for location by name|
|3|System displays search result by going to location on map||
|4||Claimant selects exact location on map|
|5|System prompts for confirmation||
|6|Claimant confirms location||