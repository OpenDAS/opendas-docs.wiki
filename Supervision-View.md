### Description

The supervision panel allows the display of one or more "supervisor" that update automatically when they receive a new value from its source (Material, Topic, other supervisor, etc).

A historic of the received data can be kept and be show under the form of charts by a click on the related supervisor.

### Configuration

* Functional Configuration

     ```
     <processname>
         <datamodel supervision="1">
             <instruction>Manage your systems</instruction>
             <supervision name="supervision_1" ></supervision>
         </datamodel>
     </processname>
     ```
Datamodel must be defined in das_data_model and associated to the acquisition method "Display Supervision"


### Graphical Overview

* Machine organization:

![screenshot Machine Organization](http://opendas.org/projects/raw-attachment/wiki/OpendasDescriptionSupervision/2011_10_27_supervision_panel.png)

* Discrete or Continuous Charts :

![screenshot Machine Organization](http://opendas.org/projects/raw-attachment/wiki/OpendasGui/GraphNewLinear.png)

