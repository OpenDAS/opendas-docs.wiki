<table>
<tr><td>Mask</td><td>Functional Config</td><td>DEMO</td></tr>
<tr><td>picking out</td><td>
<code>
    <production_pdf>
        <production>
            <instruction>Choose a production order</instruction>
        </production>
        <production_pdf context="report_mrporder">
            <instruction>Choose a document</instruction>
        </production_pdf>
        <report name="report_mrporder" type="file" material="none" save="0" show="1" print="0"/>
    </production_pdf>
</code>
</td><td></td></tr>
<tr><td>logistic</td><td>
<code>
    <signing_workcenter_change>
        <perso>
            <instruction>Select the employee</instruction>
        </perso>
        <job
            <instruction>Select the job</instruction>
        </job>
        <ack/>
    </signing_workcenter_change>
</code>
</td><td><a href="https://www.youtube.com/watch?v=7Vd3YD6Nunc">Here</a></td></tr>
<tr><td>logistic</td><td>
<code>
    <delivery_order_printout functionloop="0">          
        <odoo_do>
            <instruction>Select a delivery order</instruction>
	</odoo_do>
	<odoo_do_report context="report_picking">
            <instruction>Select a report</instruction>
	</odoo_do_report>
        <report name="report_picking" type="file" material="none" save="0" show="1" print="0"/>
    </delivery_order_printout>
</code>
</td><td></td></tr>
</table>