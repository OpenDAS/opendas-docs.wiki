### Configuration

For use on small screens, all graphical objects are adaptable, all actions are shortcutable, and the top panel is minimizable (4 types):

**Add Shortcut to button's action:**

    <Button>
        <designation>CANCEL</designation>
        <function>CANCEL</function>
        <shortcut>ESC</shortcut>
    </Button>

**4 types of top panel:**
    
    <main>
       <top>
          <model>
            <style>
               <type>normal</type>
               <type>label</type>
               <type>minimize</type>
               <type>hide</type>
            </style>
          ...
          </model>
        </top>
    </main>

Change sizes :

**For main window**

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
**For panel elements**

    // inputs, buttons, fields
    <inputs>
      <dim>
        <x>190</x>
        <y>40</y>
      </dim>
    </inputs>

### Screenshots :

![screenshot 1](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/mobile_start.png)
![screenshot 2](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/mobile-multi.png)
![screenshot 3](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/mobile-scan.png)

* DEMO Picking

![screenshot1 DEMO Picking](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/demo_picking_001.png)
![screenshot2 DEMO Picking](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/demo_picking_002.png)
![screenshot3 DEMO Picking](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/demo_picking_003.png)
![screenshot4 DEMO Picking](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/demo_picking_004.png)
![screenshot5 DEMO Picking](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/demo_picking_005.png)

* DEMO Purchase

![screenshot1 DEMO Purchase](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/demo_purchase_001.png)
![screenshot1 DEMO Purchase](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/demo_purchase_002.png)
![screenshot1 DEMO Purchase](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/demo_purchase_003.png)
![screenshot1 DEMO Purchase](http://opendas.org/raw-attachment/wiki/OpendasMobileInterface/demo_purchase_004.png)


