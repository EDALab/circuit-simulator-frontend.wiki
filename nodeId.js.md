The purpose of nodeId.js file is to help the system determine how elements are connected.
The input for nodeId.js is processed by the filter.js file, which specifies elements type, value as well as its connection list. 
The connection list contains all the connection point that each pin of the circuit element is connecting to.
When a connection point is read, the system first check if this connection point was seen before.
If it is a new connection point, a new node is created and the node will contain this new connection point. The circuit element pin is therefore connect to that node.
If the connection point exists in other nodes, the circuit element pin is said to be connected to that node.
After a circuit element pin is connected to a node, all connection points in its connection list will be added to that node unless it already exists.
If two circuit element pins are connecting to the same node, those two pins are connected.
If the connection list of a newly added circuit element pin consists of connection points from different nodes, it means that those nodes are implicitly connected.
If such implicitly connection is found, the node with a higher index number will be removed and all its content will be migrate to the node with smaller index.
Line (wire) element is removed and all nodes connect to the same wire or a group of connected wires is considered to be connected to the same node.
The element value is converted to the standard unit by multiplying or dividing an appropriate constant.
Ground node is named "GND", this is to match the specification of the PySpice. At the start of the nodeId program, a GND node is created consisting of the a implicitly added GND element. If a single point voltmeter is added, it will have a connection to that GND node. Similarly, all GND nodes are connected.