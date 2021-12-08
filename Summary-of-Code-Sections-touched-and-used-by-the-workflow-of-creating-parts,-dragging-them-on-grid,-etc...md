# Summary of Code Sections touched and used by the workflow of creating parts, dragging them on grid, etc.. 
### This was collected and accumulated thru experimentation and trial and error and console.log statements in the code to see which code sections were being hit when we performed actions in the UI
### These discoveries helped us plan what code changes/additions were needed for the subcircuit functionality and where we should put them

Workflow of Creating a Part: When clicking on a part in the right hand pane, the PartClass(data) constructor is called. From the code in this method, we see that the data param passed in is either going to be a string representing the type of the part being created, or a json containing many attributes and info abt the part, including its type. 

When you click on the part in right menu to drag it onto grid, the data passed into the subcircuit at that point is just simply a string for the part type to be instantiated, ie "resistance" for resistor. 

Inside the PartClass constructor, there is a createPart() call which is responsible for instantiating the svg element representing the subcircuit in the ui. 

It has the following code section: 
`const group = $("<g>", SVG_NS, {
      class: "editor-parts",
      id: this.id,
      opacity: "0.4",
    });
`
Notice how it stores the part id in an id attribute. This is of the form "R_1" for example for resistors. You can go to the "Elements" tab in your Chrome browser and see the index.html to find the div with id "container-grid". Expanding that, you can find svg elements for any parts that you dragged onto the grid. You will see that these SVG elements have the id attribute set to the ids of those parts on the grid. In addition, nested in the description of these svg elements you can find the sub-svg elements representing the instructions for how the svg is drawn (such svg elements are called path). Notice also that each node of a part (ie the places on the svg from which connections can be drawn) also have their own svg elements w/ class "part-point point-open". 

Back to the PartClass constructor:
The method textVisition is called at some point and it is responsible for positioning the text that is the name of the part, the default params for it, near the svg of the part. 

Notice also at the end of the constructor how the newly created part is pushed to the partsAll array. The partsAll array is the array keeping track of all the parts on the grid. partsNow is the array keeping track of all the parts currently selected in green on the grid.

The explanations for the code changes we made for subcircuit mirroring this workflow here are in the wiki page called "Commit Explanations for Code Changes for Feature: Subcircuits"
