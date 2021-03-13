Link to related issue [here.](https://github.com/EDALab/circuit-simulator-frontend/issues/10)
Screenshot for Reference: 
![port bug console log](https://github.com/EDALab/circuit-simulator-frontend/blob/christina_subcircuits_new/PortBug.PNG)

Exploration about Program structure:
Entry function: main.js: mousemoveEvent(event): switch case = grid.drawLine
Sends the drawing event to the setPath function defined in lines.js: setPath(event, 'draw') where 'draw' is the option for the process occurring.
lines.js: 

setPath(event, opt): calls callback function on Search[opt] = Search['draw'] while passing in the event object to it. 
Search is an object defined in lines.js with different properties: draw, movePart, deformation: each of these properties is an object in itself with methods defined on it. in setPath, we call the method "callback" on the draw object Search['draw'].

Code in callback method throwing the error is the call to AStartSearch constructor shown in snippet below.

![code snippet ](https://github.com/EDALab/circuit-simulator-frontend/blob/christina_subcircuits_new/codeSnippetForPortComponentBug.PNG)

Problematic areas in AStartSearch constructor:

Problem Area 1:

![problem1](https://github.com/EDALab/circuit-simulator-frontend/blob/christina_subcircuits_new/problemArea1.PNG)

Problem Area 2:

![problem2](https://github.com/EDALab/circuit-simulator-frontend/blob/christina_subcircuits_new/ProblemArea2.PNG)

check is an object of type SearchRules which initializes some validation check methods depending on the action the user is trying to do on the grid. check is initialized in AStartSearch constructor. When calling checkEnd on check object to verify if the node we have is the end node, it returns false, thereby not initializing the variable endStatus, and giving an 'undefined' error down the line when using endStatus object. 

SearchRules(nodestart, nodeend, mode) constructor in lines.js in our case, checks the switch statement to check which action we are doing (which mode we are in). In the case of first drawing a line out of a device, it detects the 'draw' action and goes into the default switch statement for that action: which sets the method checkEnd to the function: checkEndNode(node), which all it does is: check if node.point.isEqual(end); where end is an object initialized in the SearchRules constructor to be Array.clone(nodeend, 0.05);

So in AStartSearch constructor, we pass in the start node, end node, vector, and opt (which is option for the operation we are doing -- 'draw')
And the SearchRules constructor takes in start, end, and opt arguments from that. So we need to figure out why the condition in Problem Area 1 is false.

Console logs of comparison between node passed into checkEndNode and the end node which was initialized in searchRules constructor... the point coordinates are slightly different, so could be source of the issue:

![diff coordinates](https://github.com/EDALab/circuit-simulator-frontend/blob/christina_subcircuits_new/logsDiffCoordinatesForPortBug.PNG)
       
Conclusion and What I noticed:
Our port component, when moved and placed around on the grid, moves such that its pins are always eventually placed at half-squares, hence the coordinate (50.5), whereas the other devices, when moved around the grid and placed by the user, are auto-shifted to be placed at square corners (ie whole number coordinates) -- so perhaps this is the root of the problem. 

Confirmation: indeed, when trying to connect a wire coming from a resistor component to the port component let's say, then the wire from the resistor stops at the square corner just before the node position of the port, which lies in the middle of the square. The wire from the resistor cannot physically go to the middle of a square on the grid.

But how do we change this behavior for our port component?

FIX: Changed svg 'path' attribute for the port component so that it would line up with the edge of a square. Node coordinates for port were previously -30,0 (left) and 30,0 (right) ==> Now: -40,0 (left) and 40,0 (right)
