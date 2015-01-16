Data models allows to create data models that you want (ex : Employee, workcenter, ...)
## Properties of the model:

<table>
     <tr>
       <td>
          Name
       </td>
       <td>
          Name of data model
       </td>
    </tr>
     <tr>
       <td>
           Code
       </td>
       <td>
          Used in procedures for configuring acqisition method
       </td>
    </tr>
    <tr>
       <td>
           Type of data source
       </td>
       <td>
          Static: data is read one time for client and stored in memory for current session<br/>Dynamic: data is read each time it is used
       </td>
    </tr>
    <tr>
       <td>
          Localisation of data source
       </td>
       <td>
          DAS Server Internal: given by DAS server data queue </br> 
          DAS Server External: given by another data queue </br> 
          Workstation internal: (TOVERIFY) datas read locally
       </td>
    </tr>
    <tr>
       <td>
          Source data model
       </td>
       <td>
          Any string with only [a-zA-Z] characters to define data queue for "DAS Server External" <br/>
          Any local path for "Workstation internal"
       </td>
    </tr>
    <tr>
       <td>
          Validation method
       </td>
       <td>
          Integer <br/>
          Float <br/>
          Numbers and characters [a-z0-9]</br>
          Lower and upper characters and numbers [a-zA-Z0-9]<br/>
          EAN13<br/>
          EAN128 (TOVERIFY)
       </td>
    </tr>
    <tr>
       <td>
          Function name to call source
       </td>
       <td>
          (TOVERIFY) to transform datas locally read from a file into memory datas
       </td>
    </tr>
    <tr>
       <td>
          Specialized datas or specialized and global datas 
       </td>
       <td>
          (TOVERIFY)"Datas for workstation" / "Datas for workstation and datas for all workstations" <br/>
          Used to read datas on data queue
       </td>
    </tr>
    <tr>
       <td>
          Maximum length for keyboards
       </td>
       <td>
          Used to automatically limit data read on keyboard for data use
       </td>
    </tr>
    <tr>
       <td>
          Acquisition methods
       </td>
       <td>
          Data acquisition methods:<br/>
          "display keyboard"<br/>
          "display screen"<br/>
          "material" : barcode reader with type, balance, ... associated to material ID or not<br/>
       </td>
    </tr>
    <tr>
       <td>
          Maximum quantity
       </td>
       <td>
          Used in a loop count to determine maximum number of datas that can be acquired if not -1
       </td>
    </tr>
    <tr>
       <td>
          Minimum quantity
       </td>
       <td>
          Used in a loop count to determine minimum number of datas that can be acquired if not -1
       </td>
    </tr>
    <tr>
       <td>
          Parent
       </td>
       <td>
          Can be used to determine a parent data model that can be used to filter datas
       </td>
    </tr>
    <tr>
       <td>
          Child 
       </td>
       <td>
          Data models that define current data model as parent 
       </td>
    </tr>
</table>

