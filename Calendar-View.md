### Description

The Calendar View allows to show and edit data in a Task View.

### Graphical Overview

Task Overview \:

![screenshot Calendar Overview](http://www.opendas.org/wp-content/uploads/photo-gallery/Calendar%20view.png?date=2015-03-15%2009:22:33)

Task Editor \:

![screenshot Calendar Editor](http://www.opendas.org/wp-content/uploads/photo-gallery/calendar%20view%20editor.png?date=2015-03-15%2009:39:12)

### Configuration

In the table das_functional_configuration, field function_xml \:

    <?xml version="1.0" encoding="UTF-8"?> 
        <functions>
            <sequence_au_clic_btnT>
                <data0>
                    <calendar deltaT="day" lockName="1" lockDate="0"></calendar>
                </data0>
            </sequence_au_clic_btnT>
        </functions>

* Tags Glossary:
    * deltaT : define the calendar display ("day", "week", "month").
    * lockName : specifies if the user can change a event's name.
    * lockDate : specifies if the user can change a event's date. 
