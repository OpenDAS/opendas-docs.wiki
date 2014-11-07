### Description

A virtual keyboard interface with reading on peripherals integration.

### Graphical Overview

Virtual Keyboard and peripheral listening:

![screenshot Keyboard View](http://opendas.org/projects/raw-attachment/wiki/OpendasDescriptionKeyboardView/keyboardmaterialnew.png)

### Configuration

The messages and buttons of the keyboard are customizable in the field **keyboard_xml** of the table das_functional_config.

    <?xml version="1.0" encoding="UTF-8"?>  
        <keyboard>
            <window>
                <title>Clavier virtuel</title>
            </window>
            <buttons>
                <alphabetic>a z e r t y u i o p q s d f g h j j k l</alphabetic>
                <numeric>7 8 9 4 5 6 1 2 3 0 .</numeric>
                <correction>Correction</correction>
                <validation>Validation</validation>
                <cancellation>Annulation</cancellation>
                <case>Maj/Min</case>
            </buttons>
            <messages>
                <complete>Enter \max\ characters at most.You  can correct, cancel or validate your seizure</complete>
                <empty>Enable to correct an empty seizure. You can cancel or make your seizure.</empty>
            </messages>
    </keyboard>

* Tags glossary
    * Title
    * Buttons
        * \<correction\> \: Contains string for the correction button
        * \<validation\> \: Contains string for the validation button
        * \<cancellation\> \: Contains string for the cancellation button
        * \<case\> \: Contains string for the button to change the characters case
    * Messages
        * \<complete\>
        * \<empty\>