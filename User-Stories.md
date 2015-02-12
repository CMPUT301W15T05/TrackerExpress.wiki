Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned  $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

The outer pipes (|) are optional, and you don't need to make the raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | ---| ---
*Still* | `renders` | **nicely**
1 | 2 | 3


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
|5| System returns to Expense item with receipt added| |
|Exception 1| Picture too large| |
|1.1| Display Error||
|1.2| Return to step 1||
|Exception 2| Claimant presses 'Cancel'||
|2.1| System closes Camera and returns to Expense View||
