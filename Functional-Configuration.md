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

    <?xml version="1.0" encoding="UTF-8"?>
    <buttons>
      <Button>
        <designation>VALID</designation>
        <function>VALID</function>
      </Button>
      <Button>
        <designation>CORRECT</designation>
        <function>CORRECT</function>
      </Button>
      <Button>
        <designation>CANCEL</designation>
        <function>CANCEL</function>
      </Button>
      <Button>
        <designation>SWITCH</designation>
        <function>SWITCH</function>
      </Button>
      <Button>
        <designation>BEFORE</designation>
        <function>BEFORE</function>
      </Button>
      <Button>
        <designation>AFTER</designation>
        <function>AFTER</function>
      </Button>

      <Button>
       <designation>NONE</designation>
       <function>NONE</function>
      </Button>
  </buttons>

### Functions

    <functions>
      <process> 
        <data1> 
          <instruction>Effectuez votre saisie</instruction> 
        </data1>
        <ack/> 
       </process>
       ...

* Tags
 * process \: have to correspond to identifiers defined in button_xml
 * data \: data model defined in das_data_model table ( ex: persoin, persoout)
 * instruction \: contains a information visible in the top panel when the process is displayed 
 * ack \: allows the sending of process info( name, workstation) to network to execute process
