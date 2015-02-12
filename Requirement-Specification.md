Overview
---

 | Use Case | [User Stories](https://eclass.srv.ualberta.ca/mod/page/view.php?id=1356643 "Project Problem Description")
--- | --- | ---  
1 | Create claim | 1.1, 1.2
2 | Edit claim | 1.3, 1.4, 2.1, 2.2
3 | Delete claim | 1.5
4 | Edit approved claim | 7.3 - 7.5
5 | Submit claim | 7.1, 7.2
6 | Add expense item | 4.1 - 4.4
7 | Edit expense item | 4.5, 4.6, 5.1
8 | Delete expense item | 4.7
9 | Return/deny claim | 8.7
10 | [Add a picture of receipt][use case 10] | 6.1
11 | [Change picture of receipt][use case 11] | 6.2
12 | [Delete picture of receipt][use case 12] | 6.3
13 | Add and remove tags | 3.1, 3.2
14 | Search by tag / filter | 3.2, 3.3
15 | Edit tags | 3.2
16 | Approve claim | 8.1 - 8.6, 8.8
 | Unassigned user stories | 1.6, 4.8, 6.4, 9.1

**Who's doing each case:**  
Randy: 1 2 3  
Jesse: 4 5 6 16  
Parash: 7 8 9  
Sean: 10 11 12  
Peter: 13 14 15  

####*Use Case 10:* Add Receipt to Expense Item
[use case 10]: #use-case-10-add-receipt-to-expense-item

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

 | | | 
| ------------|:---------------:|:-------------|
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

 | | |
| ------------|:---------------:|:-------------|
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