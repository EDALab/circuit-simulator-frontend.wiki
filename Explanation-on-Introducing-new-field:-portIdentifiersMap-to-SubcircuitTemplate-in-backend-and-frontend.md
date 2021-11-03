This field is an object of the form:

{ P_1: "custom port name 1", P_2: "custom port name 2", P_3: "custom port name 3" }

The keys, as you can see, are the port ids which the frontend code generates automatically when users drag ports onto the grid to use in their subcircuits. These ids are unique within the context of a SINGULAR subcircuit... the counter for the port ids resets when creating every subcircuit, so each subcircuit has port ids counting up from 1... Hence, they are the keys of the portIdentifiersMap.

The values are the custom port names the users set for the ports when they were creating the subcircuit. The idea is that the port Ids are non-changeable and not viewable to the end user; they are internal. So the idea is to have a convention that says: "P_1 is always to the left of the subcircuit svg, P_2 is always to the right, P_3 is always to the top of it... etc..." so that when displaying the svg, there is a set way to display the custom port names that the user chose for the ports of those ids. 