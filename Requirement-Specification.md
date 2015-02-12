Timeline for use cases - assign times
UML



| **Use Case 10** |   **Add Receipt to Expense Item**  ||
| ------------|:---------------:|:-------------|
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

| **Use Case 11** |   **Change Receipt in Expense Item**  ||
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

| **Use Case 12** |   **Delete Receipt from Expense Item**  ||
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