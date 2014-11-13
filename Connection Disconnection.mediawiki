<table>
<tr><td>Functionality</td><td>Mask</td><td>Functional Config</td><td>DEMO</td></tr>
<tr><td>Connection/Disconnection</td><td>production</td><td>Functional Config</td><td>
<code>
<connexion disable="(_groups,!=,null)">
<persoin supercontext="persoin">
<instruction>Sélectionnez la personne concernée</instruction>
</persoin>
<store model="groups" supercontext="_groups" type="erase" />
</connexion>
<deconnexion disable="(_groups,=,null)">
<clean supercontext="_groups"/>
</deconnexion>
</code>
</td></tr>
</table>