**Bug 1:** 
When entering the 3 initials for a high score in the menu when you finish a level, you can only enter 2 out of the 3 on the display. The backend code still registers the 3 initials but the UI won't show it.


**Bug 2:**
Upon launch using git and ./run, program shows the error "Unable to locate C:\users\jonhdoe\documents\battleship\bin\Debug\Resources\sounds\siren.wav sound effect file at C:\users\johndoe\documents\battleship\bin\Debug\Resources\sounds\C:\users\johndoe\documents\battleship\bin\Debug\Resources\sounds\siren.wav"


**Bug 3:** 
When placing the battleships on the field, the ship position is +3 units extra on the y-axis from the mouse click.

**Bug 4:**
The shots counter increments every time the user clicks already shot square. 

**Bug 5:**
If you use the radom button when assigning your battleships and you have either of the battleships that are 2,3 or 5 square long and then you press play instaed of the game playing it removes the selected ship from the board.

**Bug 6:**
When playing the game there were no unhit side by side squares left yet the two by one ship hadn't been sunk. The 4x1 and 1x1 ship were sunk right next to each other. So the error could be two overlapping ships, a ship missing, or a ship partially on the board partially off the board.
[[src/Bug6]]

**Bug 7:**
High score menu is backwards, number 1 is the player who takes the most shots to clear the board where as it should be the least.