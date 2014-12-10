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
Datamodel is defined in das_data_model and associated to the acquisition method "Display Supervision"

* Supervision Template

 * Supervision panel is customizable in the field mapping of the table _das_template_supervision_.
     * **name** : Supervision name
     * **image** : A image can be used as background
     * **height_case** : Height scale
     * **width_case** : Width scale
     * **mapping** : This field appears under the following shape:

    ```
    <case>  
        <sup>
            <!-- Define the source of the supervisor to a specific material -->
            <code>1</code>
            <material>ScannerDC</material>
                
            <!-- Define the source of the supervisor to a specific material -->
            <listentopic>supervision_1</listentopic>
                
            <!-- Define the name of activemq's queue where the values from the material are send -->
            <!-- <sendtopic>topic_name</sendtopic> -->

            <!-- Define location of the component relative to the grid. A n.n value can be use (ex : 1.5) -->
                <positionX>48</positionX>
                <positionY>202</positionY>
                
            <!-- Define size of the component : By default, the value is case width/height of the grid.  A n.n value can be use (ex : 1.5) -->
            <sizeW>50</sizeW>
            <sizeH>50</sizeH>
                
            <!-- Define the shape of the component : square/circle/triangle -->
            <shape>circle</shape>

            <!-- Define the orientation of the shape. 
            - Value : horizontal/vertical/top/right/bottom/left
            -->
            <orientation>default</orientation>

            <!-- Define if the component's is filled with the color define below, or stay white -->
            <filled>1</filled>
                
            <!-- Define if the component's value is showed -->
            <displayvalue>1</displayvalue>

            <!-- Define a color for values between min and max. No min or max means infinity.
            <cmm colorr="0" colorg="210" colorb="0" min="0" max="10"></cmm>
            <cmm colorr="255" colorg="255" colorb="0" min="10" max="200"></cmm>
             -->

             <!-- Define a specific color(r/g/b) to a value (ie : 0 = red and 1 = green) -->
             <cv colorr="100" colorg="0" colorb="0" value="0"></cv>
                
             <!-- Generate value for simulate real-situation -->
             <inputGenerator min="0" max="2" continue="0" valueinterval="1" timeinterval="30000"></inputGenerator>           

             <!-- Defaut discrete, no line, 3 minutes of range -->
             <!-- Define the type of the historic graph discrete/continuous/liste-->
             <graphtype>discrete</graphtype>
                
             <!-- Define if the line between to input is paint -->
             <graphline>0</graphline>
                
             <!-- Define if the line is normal or not -->
             <graphlinetype>normal</graphlinetype>
                
             <!-- Open the graph with the last number of second/minute/day/Month/Year(s,m,d,M,Y) in the graph. (ie : "5m" = show the last 5 minutes-->
             <graphtime>3m</graphtime>
                
             <!-- Define the range of historic size -->
             <nbsaveddata>50</nbsaveddata>       
        </sup>
    </case>
    ```


### Graphical Overview

* Machine organization:

![screenshot Machine Organization](http://old.opendas.org/projects/raw-attachment/wiki/OpendasDescriptionSupervision/2011_10_27_supervision_panel.png)

* Discrete or Continuous Chart:

![screenshot Machine Organization](http://old.opendas.org/projects/raw-attachment/wiki/OpendasGui/GraphNewLinear.png)

* List Chart:

![screenshot List Chart](http://old.opendas.org/projects/raw-attachment/wiki/OpendasGuiGraphNewContinuous.png)