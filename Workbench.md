# Workbench
The workbench is a view of the user's project. A project is made of a set of steps called **nodes** that are linked with unidirectional arrows to show progression. The links represent data as output by a node going as input to the next node.

## Nodes
There can be different kind of nodes:
- **producer node**: 
  - _description_: creates output data only (e.g. reads a file/database...)
  - _in_: None
  - _out_: 1 output data
  - _parameters_: may have parameters (e.g. file format, ...)

- **interactive node**: 
  - _description_: visualize data in some way, allows the user to interactively modify data. The modified data is saved as output data.
  - _in_: takes 1 or more input data
  - _out_: 0 or more output data
  - _parameters_: None

- **computational node**: 
  - _description_: consist of a pipeline of computational services that run in a queue
  - _in_: takes 1 input data
  - _out_: 1 output data
  - _parameters_: may have settings for each computational service

## Usage scenario
Scenario 1:

1. User logs in
2. Workbench opens
3. User creates modeler node (producer node)
    - Modeler node connects to Modeler service (IP:port)
    - Workbench provides a widget that points to modeler service (IP:port)
    - User loads a model/modify the model until happy in modeler widget
4. User creates computation node
    - User creates computation pipeline…
    - …
5. User links computation node to modeler node
    - Workbench tells modeler node to pass its data (GLTF scene) to the computation node (IP:port, common RestAPI for all nodes?) (either directly or through DAT-CORE, other…)
6. User starts computation node:
    - Workbench tells modeler node to transmit its data to computation node or to DAT-CORE (RestAPI?)
    - Workbench tells computation node where to find the input data
    - Workbench starts computation node
    - Computation node finishes computing and saves its data to DAT-CORE
7. User creates Jupyter notebook node (analysis node)
    - Jupyter notebook node connects to Jupyter notebook service (IP:port)
8. User links Jupyter notebook node to computation node output
    - Workbench tells Jupyter notebook where to get the data
    - Workbench provides a widget that points to jupyter notebook (IP:port)
    - User interacts with notebook in notebook widget

