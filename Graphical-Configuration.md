For use on computer screens, all graphical objects are adaptables :

### 4 Types of top panel on process:

    <top>
        <model>
          <style>
            <type>normal</type>
            <type>label</type>
            <type>minimize</type>
            <type>hide</type>
          </style>
        ...
* Normal type:

![screenshot normal type](http://www.opendas.org/wp-content/uploads/photo-gallery/final_logistic_normal_view.png?date=2015-03-15%2014:06:03)

* Label type:

![screenshot label type](http://www.opendas.org/wp-content/uploads/photo-gallery/final_logistic_label_view.png?date=2015-03-15%2014:06:53)

* Minimize type:

![screenshot minimize type](http://www.opendas.org/wp-content/uploads/photo-gallery/final_logistic_minimize_view.png?date=2015-03-15%2014:06:35)
    
* Hide type: 

![screenshot hide type](http://www.opendas.org/wp-content/uploads/photo-gallery/final_logistic_hide_view.png?date=2015-03-15%2014:07:13)

 * Top Panel is hidden

### Customize the element sizes :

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

### Customize rows and columns for the panel
All panels are adaptable

    <bottom>
        <model>
          <nbb>
            <lines>3</lines>
            <cols>2</cols>
          </nbb>

![customize lines and cols example](http://opendas.org/projects/raw-attachment/wiki/OpendasGraphicalConfiguration/opendaslinebuttons2.png)






