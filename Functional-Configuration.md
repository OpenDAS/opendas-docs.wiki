### Top Buttons

    <?xml version="1.0" encoding="UTF-8"?>  
        <buttons>
            <Button>
                <erase>true</erase>
                <designation>Bouton1</designation> 
                <function>function_clic_btnX</function>
            </Button> 
            <Button>
                <designation>Afficheur1</designation> 
                <supercontext>data_name</supercontext>
            </Button>
       </buttons>

* Glossary Tags
 * **erase :** bool -> Hides the button if it is unavailable ( false by default)
 * **designation :** text -> Contains a text to display for the current process . Use </br> to add a new text line ( empty by default)
 * **function :** string -> Associates button to process defined in Functions.When the button is clicked, the process is launched
 * **supercontext :** string -> variable of the supercontext. This variable can be associated with data got back in the treatments of the consumers or data associated with a peripheral for the data of type measure

### Bottom Buttons


### Functions