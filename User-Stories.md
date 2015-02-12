Note to Jesse: These are my user stories -Parash

| **Use Case 7** |   **Edit Expense Item**  ||
| ------------|:---------------:|:-------------|
| *Participating Actors*| Claimant| |
| *Goal*| Claimant edits an existing expense item| |
|*Trigger* | Claimant Presses 'Edit Expense' Option||
|*Precondition*| Expense exists prior (implies Claim that expense is attached to exists as well) ||
|*Postcondition*| Expense item is changed to user's desire ||
|*Basic Flow*| *System Responsibility*| *User Intention (Claimant)*|
|1|System displays list of Claims| |
|2| | Claimant clicks Claim that contains the expense they wish to edit|
|3| System lays out list of expenses of claim | |
|4| | Claimant long presses expense they wish to edit|
|5| System opens up menu with 'Edit Expense' and 'Delete Expense' options | |
|6| | Claimant presses 'Edit Expense' option |
|7| System opens up screen with expense details already in editable fields along with a 'Save' and 'Cancel' button | |
|8| | Claimant edits fields to their desire and presses 'Save' button |
|Exception 1| Claimant presses 'Cancel' button | |
|1.1| Return to step 3 | |
|9| System opens up screen with list of expenses of the respective claim, with expense updated | |

| **Use Case 8** |   **Delete Expense Item**  ||
| ------------|:---------------:|:-------------|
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

| **Use Case 9** |   **Return claim**  ||
| ------------|:---------------:|:-------------|
| *Participating Actors*| Approver| |
| *Goal*| Approver returns a claim| |
|*Trigger* | Approver presses the 'Return Claim' button ||
|*Precondition*| A Claimant has sent Approver a Claim ||
|*Postcondition*| Expense item is deleted ||
|*Basic Flow*| *System Responsibility*| *User Intention (Approver)*|
|1| System displays list of Submitted Claims| |
|2| | Approver clicks claim they wish to view |
|3| System shows screen with the claim's details, a comment box, a 'Return Claim' button and a 'Approve Claim' button | |
|4| | Approver reads over claim and its expenses, then places his/her comments in the comment box, and then presses the 'Return Claim' button |
|Exception 1| Approver does not fill in comment box | |
|1.1| System asks if approver is sure they want leave the comment box blank and displays 'Yes' and 'No' buttons ||
|1.2| |Approver selects 'Yes' |
|1.3| Go to step 5 | |
|1.4| |Approver selects 'No' |
|1.5| Go to step 3 | |
|5| System returns to list of Submitted Claims with recently returned claim missing | |