### Installation

<a href="http://getopenerp.com/install-odoo-v8-ubuntu-github/" target="_blank">=> Odoo Installation Guide</a>

### Configuration



Edit the config file :

    admin_passwd = admin
    db_host = localhost
    db_port = 5432
    db_user = opendas
    db_password = opendas
    db_name = opendas_data,opendas_config // If created else no
    addons_path = ./addons,/home/opendas/workspace/opendas/opendas-addons

### Starting up

    /opt/openerp/odoo -c /etc/openerp-server.conf

<a href="http://localhost:8069/" target="_blank">=> Launch Odoo</a>

### Databases Creation

You must create two databases : 
* **configuration database**
  * module to be installed \:
    * opendas_server
* **target database**
  * module to be installed \:
    * opendas_server_extended_hr
    * opendas_server_extended_mrp
    * opendas_server_extended_purchase
    * opendas_server_extended_sale
    * opendas_server_extended_stock

<a href="https://doc.odoo.com/7.0/book/1/1_1_Inst_Config/1_1_Inst_Config_db_create/" target="_blank">=> Help</a>