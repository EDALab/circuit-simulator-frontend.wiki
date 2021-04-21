main.js houses general-purpose methods that handle various functionality ranging from: mouse events, drawing the grid, applying event handlers, and more. 

The request initiation part is written in the part "// Start the simulation" (around line 713). When the user press the run button, the system will check if there exist an AC voltage / current source and send a DC / Transient simulation accordingly. 

The "//Quick Measurement Start" part (around line 820) specifies the quick measurement request initiation. It will read the nodes user input, substitute it with a voltmeter and then send the request.

To add a new sidebar, you can follow a similar manner to the part "//Open the static output sidebar" in around line 676. Change the sidebar name accordingly. Also, in the "//Mouse click shady" part, (line 1016), if the newly appended sidebar is open, it should be closed upon clicking the shade area.