 OpenDAS graphical user interface is divided in three parts :
 * "header" : menu buttons
 * "body" : body of the window
 * "footer" : cancellation tabs, pagination and validation of choices. 

All the tabs of the header are connected to a sequence to be executed.

### Glossary :
* mask : Choice of the type of procedures to display in the header.
    Mask allows to parametrize procedures displayed in the station.It allows in addition to parametrize fonts, colors, aspects and buttons gradation of body,
   header and footer, as well as background colors, especially when the same station can be used for several masks. That can be useful when the same physical post is
    used by several teams in the day, the week or the month, example : 
  * The morning check of receptions
  * Shippings in the afternoon 
* screen : data display mode

Add Shortcut to button's action:

    <Button>
      <designation>CANCEL</designation>
      <function>CANCEL</function>
      <shortcut>ESC</shortcut>
    </Button>

### 4 types of top panel:
For use on small screens, all graphical objects are adaptable, all actions are shortcutable, and the top panel is minimizable (4 types):

    <main>
      <top>
        <model>
          <style>
            <type>normal</type>
            <!--<type>label</type>-->
            <!--<type>minimize</type>-->
            <!--<type>hide</type>-->
          </style>

### Change sizes :

**For main window :**

    <?xml version="1.0" encoding="UTF-8"?>
    <panel>
      <main>
        <fen>
          <global>
            <dim>
              <x>240</x>
              <y>320</y>
            </dim>
            ...

**For panel elements :**

    ...
    <inputs> <!-- buttons, fields, ...-->
      <dim>
        <x>190</x>
        <y>40</y>
      </dim>
    </inputs>
    ...


### Graphical Overview

**Selection of screen : List of generics**

![Generics List](http://opendas.org/projects/raw-attachment/wiki/OpendasGui/gui.png)

Selection screen with parent \:

![Generics List with parent](http://opendas.org/projects/raw-attachment/wiki/OpendasGui/ps.png)




