## subcircuit svg in the parts menu after creating subcircuit is not displayed fully correctly but somewhat working

main.js: In the "create subcircuit" workflow method, added logic to add the svg of a created subcircuit to the parts menu on the left side of the screen. This logic involved adding the string of text for the html button containing the subcircuit svg specs. Context: the html for the grid page is such that the parts menu is made up of successive div components, each of which contains 3 parts max, up until the last row which at the time contained just one part: the port part. So our logic had to get the list of divs by their class "div.parts-menu" using jquery, and then focus on the last div and check if the number of button components inside it (which correspond to parts) is < 3 or exactly = 3. If < 3, then add our new subcircuit part into that div by just using the button html specification text and concatenating that to the lastDiv.innerHTML. But that gave some issues because we were concatenating text to the innerHTML and that wasn't 100% clean in translating that to the actual html component... We knew there had to be a better way of doing this.

We also had started playing around with drawing the SVG for the subcircuit and deciding the length of the sides etc...

## fixed appearance of subcircuit svg in parts-menu button but still cannot drag and use subcircuit on grid

subcircuits.js: We made a method buildSubcircuitSVGForPartsMenuButton to streamline the process of building up the SVG that would be used in the parts menu for a subcircuit part. It takes in a subcircuitHTMLId, which we decided should be of the format: typeOfSubcircuit-SubcircuitCustomNameChosenByUserWhenItWasCreated. This is because, we wanted to initialize the type variable of the newly created subcircuit as one of the predefined possible subcircuit types (eg: subcircuitTwoPort, subcircuitThreePort) so that we could use the appropriate subcircuit template from the list of templates that subcircuits of the same type share. We also then wanted to set the attribute "introduction", which is in every part/subcircuit template and is responsible for the name that appears in the UI whenever someone hovers over a part in the parts menu, to be the custom name the user set for the subcircuit, so we had to set the intro variable dynamically in this method as well based on the input it receives. Hence the format of subcircuitHTMLId. Other than that, it starts building the HTML svg element and for that, we reused a lot of the code from the method annotated with "//Add device icon" in parts.js.

Another change to note in subcircuits.js is that in createPart, when dynamically building the id, we set it to be this..id + "-" + this.name again to match the format we had decided on of type-customName.. if you add console statements or debug using breakpoints and chrome devtools, you will be able to see the format of this id. It should be noted that createPart is responsible for drawing the svg when you as a user click on a part in the parts menu and drag it out to the grid. We found through trial and error that we were getting errors when the id used in createPart didnt match the id for the svg html element for the part when it is in the parts menu.

main.js: in "create subcircuit" workflow, now, when the last Div has a count of buttons < 3, then the way to add our button element is through "lastDiv.appendChild(button)" and the button at this point is created through "button = document.createElement("button");" so it is yet to be populated with the svg for the subcircuit. Else, if the last div has more than 3 parts already, we create a new div to add onto the list of divs and again append the button as its child. After either scenario is executed, we populate the html button tag which is distinguished by the unique subcircuitHTMLId with the svg for the subcircuit by using our method buildSubcircuitSVGForPartsMenuButton.

## Fixed subcircuit constructor and still working on draggng subcircuit components to grid

main.js: commented out the code related to parameters.init since it was throwing an error but actually did not do anything of meaning also, made sure to call the subcircuit constructor when a user clicked on a subcircuit in the parts menu, and otherwise use the already existing partclass constructor. The way we detected if the user had clicked on a subcircuit in the parts menu was by checking if the subcircuit ID had the word "subcircuit" in it, which it does, since we made sure subcircuitHTMLId was of the form type-customName where type is usually of the form: subcircuitXPort where X is a number.

subcircuits.js: In subcircuit constructor, added if-else statement to handle 2 cases:

Data passed into the constructor is a full blown json object representing the subcircuit to be built and so we initialize
Data passed into the constructor is just the subcircuitHTMLId of format "type-customName" and so we simply initialize this.partType and this.name
The reason for these 2 cases is that: The first case is executed when we call the Subcircuit constructor in our "create subcircuit" workflow in main.js which is when the user first creates the subcircuit and subsequently the subcircuit part will be added to the parts menu. The second case happens in main.js as described above when the user clicks on the already existing subcircuit part in the parts menu in order to place it on the grid and actually use it. At that point, all the info available to us when we click on the subcircuit is its id and so that is all we pass in. Then, when the circuit which contains this subcircuit is sent to the backend to run a simulation on it, we send the circuit json to the backend which will include the other parts it contains as well as the subcircuit(s) it contains. The subcircuit info sent will be just the id which will contain the subcircuit type and name which can be used to identify it in the backend's database and pull up the info on what the subcircuit itself is made of (is it resistors in series? parallel? is there a capaitor maybe? what are the resistance/capacitance values? etc...)

## Subcircuit can now be dragged and dropped onto grid but still bugs to fix with appearance

This commit is mostly adding some console statements to understand what goes on. Other than that, the change we did to allow the subcircuit to be dragged and dropped onto the grid was the following: subcircuits.js: in subcircuit constructor, the last line: "partsAll.push(this)" was commented out by us in the very beginning of starting to set up and work on subcircuit feature because we thought we would be using the subcircuit constructor only to create a subcircuit that would be placed onto the parts menu, and thus we would not need to add it to the partsAll array which is reserved to store the components that are currently on the grid. However, if we do not add it to partsAll, then we cannot draw wires from the subcircuit once it is dragged onto the grid because we get errors in the workflow of creating wires that are due to the part that we clicked on not being found in the partsAll array. So uncommenting this line out made the subcircuit "findable" in the partsAll array and we were able to draw wires from it.

A side thing we tried is to modify the txtLocate attribute for the subcircuit template object from 14 to 5 to see if it would improve the subcircuit appearance on the grid, as the text used to show the name of the subcircuit is too far from the actual subcircuit. But that did not work.

## changed delimiter for subcircuit SVG HTML element id from - to _ due to existing findPart method using - as delimiter which introduced bugs when dragging subcircuit from parts menu to grid

main.js: changed subcircuitHTMLId from using "-" as delimiter to using "_" due to the fact that the findPart method in the codebase splits according to the "-" delimiter since in some cases, the input to findPart is a component's node, rather than its id... eg the input will be: "R_1-1" which uses "-" and so splitting by "-" will get rid of the index identifying which node of the component is being used... however, if we use it as well for our subcircuit id of form "type-customName", that creates some problems since we would need to differentiate between when "-" is present because it is a node or because it is a subcircuit.

subcircuits.js: changed all references to "-" to "_" accordingly.

## added if condition in findPart method that looks in partsAll array so that if part we are looking for is a subcircuit, then parsing the id will take into account the different format of subcircuit id, also prevented user from choosing custom subc name with _ delimiter that we use

collection.js: in findPart, added if condition to check if the id passed into the findPart method contains "X_", meaning it would be a subcircuit.. this is not the HTMLID, but the id used for parts on the grid. it is of the form: customname_X_number to uniquely identify a subcircuit instance on the grid as being modeled after a certain customname subcircuit, but also a specific instance X_number of that subcircuit.

subcircuits.js: subcircuit constructor: modified it to take in a boolean for if the subcircuit is a concrete instance -- this means that the boolean lets us know if the subcircuit we wanna create rn is the general subcircuit that goes into the parts menu, or it is actually a result of clicking on the subcircuit button in parts menu and dragging it onto the grid to make a concrete subcircuit instance used on the grid. If it is a concrete subcircuit actually being used on the grid, then we added a if condition in the constructor to perform all those statements about positioning etc.. but if it isn't, dont do those.

## Changed pin coordinates of subcircuits to lie on grid square corners to be able to draw lines out of them and modified findPart to parse subcircuit pin IDs to extract X_number from a pin ID of the form X_number-number

collection.js: findPart method: 
code for it looks like this: 
``` 
//Return device object based on device ID
    findPart(tempid) {
        if (!tempid) {
            return (false);
        }
        let id;
        const isSubcircuit = tempid.includes("X_"); // TODO: restrict users from using custom names for their subcircuits that contain the delimiter character we use: "_" - do it in main in validateSubcircuit
        if(isSubcircuit) { // had to do this because we have subcircuit id for the svg <g> html element of the subcircuit svg that we set to be customname_X_[number]
            // due to us needing to have name and X_[number] to uniquely identify a subcircuit part 

            // In both cases we are trying to isolate id = X_number, since it is the id used in partsAll array

            // If the tempid passed is of the form X_1-1 for example, use this split
            // In this case, we are dealing with a pin of a subcircuit part
            if(tempid.includes("-")) {
                var substringsOfId = tempid.split("-");
                id = substringsOfId[0];
            }
            // Otherwise the tempid is of the form subcircuitName_X_number, which means we are
            // dealing with a subcircuit part itself, so we split with the _ as a delimiter

            // The only reason why we would ever have an ID for the subcircuit of the form subcircuitName_X_number
            // is because this ID is used as subcircuit id for the svg <g> html element of the subcircuit svg built in createPart()
            // so that we can easily identify it with our own eyes when we inspect code. 
            else {
                var substringsOfId = tempid.split('_');
                id = substringsOfId[1] + "_" + substringsOfId[2];
            }
        } else {
            id = tempid.split('-')[0];
        }
```

The 
```
else {
            id = tempid.split('-')[0];
     }
```

portion was the original code found there and was based on the author of the original code sometimes passing in the node format of: X(or any component symbol)_number-number for one of the nodes of the component X_number. and so we had to add additional special cases to handle when actually we are dealing with a subcircuit id or subcircuit node

subcircuits.js: we commented out the templates for subcircuitOnePort and Three and Four Port to make it clear what we have done so far.
We also changed the pin locations for the subcircuitTwoPort to be:

```
pointInfor: [
        {
          position: [-40, 0],
          direction: [0, -1],
        },
        {
          position: [40, 0],
          direction: [0, 1],
        },
      ],
```
like the pins of the port component because we were running into the same error/bug we had with the port component not being able to draw a wire from it (it related to AStarSearch) -- there is also a wiki page about this port BUGFIX to be checked out. The reason for this bug is because the pin locations we custom set were not exactly lying on a grid square corner, which causes issues with the pathfinding algorithm as I believe it uses a magic number constant to round coordinates for path finding and for pins and not having the pin on a square corner messes that up. So we followed the advice of that bugfix report. 

**TODO: link the BUGFIX wiki page here**

## fixed bug in drawing wire from 2 port subcircuit - removed reassignment of this.name to this.id in createPart() subcircuit method

Did exactly as said in commit message.. we wanted the name of the subcircuit <g> html element to have format: subcircuitCustomName_X_number 

## Added if statement in filter method to detect subcircuit as part of overall circuit simulation

filter.js: we noticed that after all our work to get wires successfully drawn from subcricuit and to drag it onto the grid, when sending circuits containing subcircuits for simulation, the subcricuit was not detected as part of the circuit. This is because:
- We were missing an if statement in the filter method for the case of dealing with a subcircuit component (where id includes X_). 
NOTE: we already had an if statement to deal with a subcircuit component in the nodeId method due to us making that change early on when starting the project because we anticipated the need for it. So to be clear, we need if statements to deal with subcircuits in BOTH the filter and nodeId methods because they are executed in succession when processing circuit data to send to the backend. There is also a wiki page with some exploration and explanation about nodeId and filter methods and how they work to process circuit data. 

**TODO: link the nodeId/filter algorithm exploration/explanation wiki page here**

## Added subcircuit name validation checks before creating subcircuit to make sure special characters like _ and - and more are not used because they break functionality

main.js: in the "create subcircuit" workflow, added validation checks that made sure that the subcircuit name did not include "-" and "_" characters because we used them as delimiters and having them part of the custom name would mess up our delimitation logic
also made sure it did not include some other special characters that were messing with jquery as they were being interpreted as commands and such

## Delete subcircuit parts from grid once subcircuit created
This commit was to implement part of the create subcircuit story which we had wanted to for a while
main.js: in the "create subcircuit" workflow, added a step to delete the subcircuit components on the grid once the backend had responded with a successful subcircuit creation. To find out how to programmatically delete the parts on the grid that were used to create the subcircuit, we used the same code snippet that is used for the code where a person clicks on the context menu option that says "delete". It is added below for reference and can be found in main.js:

```
//delete
context.on("click", "#parts-delete", function (event) {
  if (event.which === 1 && !grid.totalMarks && !$(this).hasClass("disable")) {
    contextSet();
    partsNow.forEach((n) => n.deleteSelf());
    partsNow.deleteAll();
  }
  return false;
});
```

## attempt at getting ports labeled when dragging subc onto grid - accomplished a lot in pipeline to do it but dragging subcircuit bugs at the moment (as in i cant drag cuz i get error console message) cuz need to figure out how to display the new portIdentifiers in textVisition method responsible for displaying svg text

Added a property to a subcircuit two port template. the object is a list of port identifiers, each identifier of the format: portId--portCustomName, with port IDs being of the format: P_number

## changed the way portIdentifiers are formatted into now a hashmap where key is portId and value is port custom name
portIdentifiersMap: { portId1: portCustomName1, portId2: portCustomName2, etc..}
example: port ids are in the format: P_1 usually, and custom name is a custom name chosen by the user when building their subcircuit
so an example of a port identifier map could be: { "P_1": "INPORT", "P_2": "OUTPORT" }

Now, custom port names appear on the subcircuit svg when it is dragged onto the grid, but they are stacked vertically along w/ the subcircuit custom name
How I managed to get the custom port names displayed at least: added this code snippet in the createPart method in subcircuits.js file
`for(let i = 0; i < Object.keys(this.portIdentifiers).length; i++) {
        tempDate.append($("<tspan>", SVG_NS).text(this.portIdentifiers["P_" + (i+1)])); // appends the custom name that is accessed by the key that is the port ID in the portIdentifiers map! 
      }`
Need to modify the textVisition method to place them next to their respective ports on left and right side (in case of 2 port subcircuits) and in predetermined locations as well for more than 2 ports - for this, need to understand the coordinate math and variables used in the code and also could probably change the dx and dy attributes of the svg of a subcircuit on the grid in the "Element" tab of the inspection console in google chrome and observe the change in text location to get an idea about the coordinate system used in the svg 

Bug from last commit was resolved not sure how

- NEED to also figure out convention for port ids: P_1 is gna refer to the port on the right of a subcircuit always? and P_2 is gna refer to the port on the left of the subcircuit always? regardless of the auto-generated frontend ids P_1 and P_2 that could label the left and right port respectively... maybe our port ids should thus be 1, 2, 3... since here we are defining port ids that are according to our numbering convention: ie, always number left port = 2, right port = 1, top port (in case of 3 port subcircuit) = 3, etc... regardless of for example, if user/frontend auto-generated names: P_1 for port in position 2, P_3 for port in position for example... 
Nodes are already numbered 0, 1 by default and 0 and 1 are left and right respectively... so figure out how to apply that to ports