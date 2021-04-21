The button for the transient simulation is written as "AC". When user put AC voltage source / AC current source, and then press the run button, a transient simulation will be conducted.

The system will check the input in the setting panel to get the simulation time and frequency. These data will be appended to the result of nodeId and together send to the backend.

When the backend server send the result back, the result of all the voltmeters will be plotted in the top of the transient result sidebar, and the result of all the ammeters will be plotted in the bottom of the transient result sidebar.

The plotting is powered by canvas.js, users can zoom in the graph by dragging the focus point, or hover their mouse to obtain detailed data.