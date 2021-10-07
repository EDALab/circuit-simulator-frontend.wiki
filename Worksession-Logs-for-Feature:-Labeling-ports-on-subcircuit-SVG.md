Goal: when dragging subcircuit SVG onto the grid, display labels for the names of the ports near the port locations (these names can be the default port names assigned by the application code or the custom names assigned by users themselves)

## Worksession 10/5/2021

So, steps done during worksession along with observations:
1. Add portIdentifiers property (it is an array of strings) as a property of the subcircuit object. Format of a portIdentifier string is basically the auto-generated port label by the application (ie P_1 or P_4 for example...etc..) and concatenated with the user's custom name (or the application-generated name) (using the delimiter -- between them)
Full example: P_1--outport --> case of user choosing "outport" as custom name
P_1--P_1 --> case of user sticking with application-generated name

2. Then, found that the method createPart() is called in the constructor of the subcircuit which is called in the click method in the main.js -- specifically, the constructor is called such that it is making a CONCRETE INSTANCE of the subcircuit right now, ie an instance of the subcircuit on the grid; the click event is triggered when user clicks on an svg button in the side parts menu in order to place a part (or subcircuit) on the grid. Inside createPart, the code keeps appending tspan elements to the svg html component, and these tspan elements are children of the text component that is added before them. There is already a tspan for the "textMain" variable, which is the name of the part/component being dragged, and there are also tspans for each element of the "propertyVision" array, which, when looking at how it is initialized, is just the array containing the different texts for the properties of said component (example: for a capacitor, it would have the property of its capacitance so eg: 10uF. So what I did is I added tspan components containing the text that is in each portIdentifiers indexed element. But they were not being displayed still. The code snippet i added in createPart is shown below:

`for(let i = 0; i < this.portIdentifiers.length; i++) {
        tempDate.append($("<tspan>", SVG_NS).text(this.portIdentifiers[i]));
      }`

3. To figure out why they were not being displayed on svg when dragging subcircuit, i noticed that the text component being added to the svg html element in createPart() had the class "features-text". So after control + F -ing it in the codebase, i found it was used in the textVisition() method, which I also found is responsible for placing the text on the svg/grid and therefore displaying it. I also added a breakpoint on the code snippet i showed above and looked at the variables during debugging in the chrome browser and saw that the portIdentifiers array, while this above code was executing, was empty! This is because the subcircuits constructor, when it is in the mode of creating a concrete instance, needs the subcircuit attributes reinitialized (no persistence from db or object permanence). We had already passed in partType-subcircuitCustomName as data to the subcircuit in case of concrete instance to reinitialize these values before, so i thought of modifying the constructor yet again to accept more info in the concrete instance case: the portidentifiers array. After making this change and following the breakpoint and execcution using chrome debugger, i saw that the portIdentifiers array was being detected as full when the createPart() method was called from within the subcircuit constructor, but still no text displayed on svg. 

So far, I can see the following error message: 

`Uncaught TypeError: cur.mouse is not a function`

`at PartsCollection.putDownParts (script.min.js:11257)`
    
`at HTMLDivElement.<anonymous> (script.min.js:1411)`
    
`at HTMLDivElement.dispatch (script.min.js:3993)`
    
`at HTMLDivElement.elemData.handle (script.min.js:3907)`
    
`at HTMLButtonElement.click (script.min.js:670)`
    
`at HTMLDivElement.dispatch (script.min.js:3993)`
    
`at HTMLDivElement.elemData.handle (script.min.js:3907)`

And by placing some breakpoints in createPart as well as textVisition methods, I have a rough idea of where the bug is in terms of general area, but will delve more deeply into it to fix it in subsequent worksessions. To fix this bug, we will need an understanding of the math the code uses when playing around with coordinates to place different pieces of text onto a part svg. 

## Worksession 10/6/2021: 
The above bug is gone now, and subcircuit can now be dragged and displays the custom port names. Not sure how this bug is no longer appearing. 

Made design changes to the portIdentifiers property: 
Instead of it being a list of strings where "--" is a delimiter, decided to change it to become a javascript object (hashmap) where keys are the port IDs which are of the form "P_[integer]" and the values are the port custom names that the user gives the ports. If the user did not change the default name, the value is the default name, which is same as id. 

Why did I change it? Having a delimiter limits what the user can use as a custom name, which we already did for the subcircuit custom name, and probably for port custom name, the same restrictions for characters that are not allowed apply. But these restrictions exist due to the pre-established code not written by us; therefore, we do not want to add onto the list of restrictions and have to parse things to manipulate the port name/id... better to have them as properties separate from each other. 

Currently, the subcircuit can be dragged, but the custom port names are just placed vertically below the custom port name. I will need to change this behavior by modifying the textVisition function in subcirucits.js. This function is responsible for placing the text related to a part. I need to also probably make sure the node svg has a property that stores the port id/port custom name combo to identify which node on the grid corresponds to which custom port name internally. As in, when user connects something to a node of the subcircuit, the frontend detects a connection sure, but we should make sure that there is a tie between this node and the port name given to that node's location, so that when we send info to the backend, the netlist is built right. Need investigation. 
Example of how subcircuit currently appears on grid: 

![subcircuit with custom port names displayed](https://github.com/EDALab/circuit-simulator-frontend/blob/christina_subcircuits_new/subcircuit%20with%20custom%20ports.PNG)