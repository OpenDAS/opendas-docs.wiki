Functionality | Mask | Functional Config | DEMO
------------- | ---- | ----------------- | ----
Connection/Disconnection | production | <connexion disable="(_groups,!=,null)">
                                        <persoin supercontext="persoin">
                                        <instruction>Sélectionnez la personne concernée</instruction>
                                        </persoin>
                                        <store model="groups" supercontext="_groups" type="erase" />
                                        </connexion>
                                        <deconnexion disable="(_groups,=,null)">
                                        <clean supercontext="_groups"/>
                                        </deconnexion>
</td>
</table>