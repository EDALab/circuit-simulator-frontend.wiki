# Summary Explanation: 

partsAll array is a global array of all the devices currently on the grid; it is accessible by multiple files. 

For running simulations on a circuit on the grid:
Before applying filter.js, we take in the partsAll array, and apply connectGraph() method on it. connectGraph() is responsible for identifying the different groupings (circuits) of devices on the grid at the moment. It returns a list of lists, each list in the larger output list represents a circuit on the grid. If connectGraph() returns a list of size larger than 1, then we have more than 1 circuit on the grid and the program cannot decide which to simulate, so an error is thrown.

Otherwise, if only 1 circuit is on the grid, we choose the element at the 0th index (the only element in the output list) of the output of connectGraph(), which will give us the circuit in its raw initial form -- just a list of components. 

Filter.js turns the array of devices into a hashmap of devices where the key is an integer starting with -1 reserved for ground component, and going up 0, 1, 2, etc... depending on number of components. The components in the hashmap have the bare minimum info needed to represent a device and send it over to the backend for simulation:

Every device has the following template of attributes after filter.js:
connect: is an array of size equal to the number of other devices this device is connected to. 

`{ id: '', type: '', value: [], connect: [], name: value.name }`

nodeID.js then takes the filtered circuit and simplifies it further to the point where every device after applying nodeID.js on the circuit, has the following format: 

`{ id: '', name: '', value: '', node1: '', node2: ''}`

The output of nodeID  is a hashmap as well, but the keys are the 1-letter abbreviations of the names of components (ie C for capacitor, R for resistor, etc..) and the values indexed by the keys are lists of the devices of that type. 
 
## Take the below example circuit: 

![example circuit](https://github.com/EDALab/circuit-simulator-frontend/blob/christina_subcircuits_new/exampleCircuitForDocumentation.PNG) 

### Raw initial form of circuit after calling connectGraph() on partsAll array and taking the 0th circuit:
{
    "0": {
        "partType": "capacitor",
        "id": "C_1",
        "input": [
            "100μ"
        ],
        "rotate": {
            "0": [
                1,
                0
            ],
            "1": [
                0,
                1
            ]
        },
        "position": {
            "0": 960,
            "1": 180
        },
        "connect": [
            "line_1",
            "line_4"
        ],
        "current": {

        },
        "circle": [{
                "0": {

                },
                "length": 1
            },
            {
                "0": {

                },
                "length": 1
            }
        ],
        "name": "C_1",
        "elementDOM": {
            "0": {

            },
            "length": 1
        }
    },
    "1": {
        "partType": "dc_voltage_source",
        "id": "V_1",
        "input": [
            "12"
        ],
        "rotate": {
            "0": [
                1,
                0
            ],
            "1": [
                0,
                1
            ]
        },
        "position": {
            "0": 800,
            "1": 260
        },
        "connect": [
            "line_1",
            "line_2"
        ],
        "current": {

        },
        "circle": [{
                "0": {

                },
                "length": 1
            },
            {
                "0": {

                },
                "length": 1
            }
        ],
        "name": "V_1",
        "elementDOM": {
            "0": {

            },
            "length": 1
        }
    },
    "2": {
        "id": "line_1",
        "way": {
            "0": {
                "0": 800,
                "1": 220
            },
            "1": {
                "0": 800,
                "1": 180
            },
            "2": {
                "0": 920,
                "1": 180
            },
            "length": 3
        },
        "circle": [{
                "0": {

                },
                "length": 1
            },
            {
                "0": {

                },
                "length": 1
            }
        ],
        "connect": [
            "V_1-0",
            "C_1-0"
        ],
        "partType": "line",
        "current": {

        },
        "elementDOM": {
            "0": {

            },
            "length": 1
        }
    },
    "3": {
        "id": "line_2",
        "way": {
            "0": {
                "0": 800,
                "1": 300
            },
            "1": {
                "0": 1000,
                "1": 300
            },
            "length": 2
        },
        "circle": [{
                "0": {

                },
                "length": 1
            },
            {
                "0": {

                },
                "length": 1
            }
        ],
        "connect": [
            "V_1-1",
            "line_4 line_3"
        ],
        "partType": "line",
        "current": {

        },
        "elementDOM": {
            "0": {

            },
            "length": 1
        }
    },
    "4": {
        "partType": "reference_ground",
        "id": "GND_1",
        "rotate": {
            "0": [
                1,
                0
            ],
            "1": [
                0,
                1
            ]
        },
        "position": {
            "0": 1060,
            "1": 320
        },
        "connect": [
            "line_3"
        ],
        "input": [

        ],
        "current": {

        },
        "circle": [{
            "0": {

            },
            "length": 1
        }],
        "name": "GND_1",
        "elementDOM": {
            "0": {

            },
            "length": 1
        }
    },
    "5": {
        "id": "line_3",
        "way": {
            "0": {
                "0": 1060,
                "1": 300
            },
            "1": {
                "0": 1000,
                "1": 300
            },
            "length": 2
        },
        "circle": [{
                "0": {

                },
                "length": 1
            },
            {
                "0": {

                },
                "length": 1
            }
        ],
        "connect": [
            "GND_1-0",
            "line_2 line_4"
        ],
        "partType": "line",
        "current": {

        },
        "elementDOM": {
            "0": {

            },
            "length": 1
        }
    },
    "6": {
        "id": "line_4",
        "way": {
            "0": {
                "0": 1000,
                "1": 300
            },
            "1": {
                "0": 1000,
                "1": 180
            },
            "length": 2
        },
        "circle": [{
                "0": {

                },
                "length": 1
            },
            {
                "0": {

                },
                "length": 1
            }
        ],
        "connect": [
            "line_2 line_3",
            "C_1-1"
        ],
        "partType": "line",
        "current": {

        },
        "elementDOM": {
            "0": {

            },
            "length": 1
        }
    }
}

### After applying filter.js: Notice how we have a GND_Abs (absolute ground) and a specific ground GND_1
Notice how lines are still considered their own separate entities -- they are parts in and of themselves

{
    "0": {
        "id": "C_1",
        "type": "C",
        "value": [
            "100μ"
        ],
        "connect": [
            "line_1",
            "line_4"
        ],
        "name": "C_1"
    },
    "1": {
        "id": "line_4",
        "type": "W",
        "value": [

        ],
        "connect": [
            "line_2 line_3",
            "C_1-1"
        ]
    },
    "2": {
        "id": "line_3",
        "type": "W",
        "value": [

        ],
        "connect": [
            "GND_1-0",
            "line_2 line_4"
        ]
    },
    "3": {
        "id": "GND_1",
        "type": "REF",
        "value": [
            null
        ],
        "connect": [
            "line_3"
        ],
        "name": "GND_1"
    },
    "4": {
        "id": "line_2",
        "type": "W",
        "value": [

        ],
        "connect": [
            "V_1-1",
            "line_4 line_3"
        ]
    },
    "5": {
        "id": "V_1",
        "type": "V",
        "value": [
            "12"
        ],
        "connect": [
            "line_1",
            "line_2"
        ],
        "name": "V_1"
    },
    "6": {
        "id": "line_1",
        "type": "W",
        "value": [

        ],
        "connect": [
            "V_1-0",
            "C_1-0"
        ]
    },
    "-1": {
        "id": "GND_Abs",
        "type": "REF",
        "value": 0,
        "connect": [
            ""
        ]
    }
}

### After nodeID.js: 
Notice how it got rid of the lines as parts. Instead, devices/components that were connected to the same line are now shown to be connected through each other due to their matching node values -- nodeID effectively cuts out the middleman and identifies what nodes each device is connected to, so that in the backend, it is easy to use this json with the PySpice api, which requires specifying left and right nodes of a device when we want to add it to a circuit (building up a netlist). 

{
    "C": [{
        "id": "C_1",
        "name": "C_1",
        "value": 0.0001,
        "node1": "0",
        "node2": "gnd"
    }],
    "V": [{
        "id": "V_1",
        "name": "V_1",
        "value": 12,
        "node1": "0",
        "node2": "gnd"
    }]
}

Notice another quirk of nodeID: 
For a resistor and capacitor in series, without anything connected to their outward ports, nodeID outputs the following: 
The outward unconnected nodes by default get initialized to "gnd"... 
{"R":[{"id":"R_1","name":"R_1","value":10000,"node1":"gnd","node2":"1"}],"C":[{"id":"C_1","name":"C_1","value":0.0001,"node1":"1","node2":"gnd"}]}

Explanation of nodeID algorithm: 
Can be found in nodeID.js file alongside the code through comments. 
A node is a point in the circuit, represented by all the components connected at this point. It is the juncture where these components meet, and it is represented as a list of the components that meet there. For example, R_1-0 is the 1st pin (as in the left point of connection to the resistor R_1) of the resistor R_1, and it is connected to line_1. So the node joining these 2 things together is represented as [R_1-0, line_1]: an array of the pins/lines connected at this node/juncture. 
