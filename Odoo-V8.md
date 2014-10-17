### Installation

<a href="http://getopenerp.com/install-odoo-v8-ubuntu-github/" target="_blank">=> Odoo Installation Guide</a>

### Configuration



Edit the config file :

    admin_passwd = admin
    db_host = localhost
    db_port = 5432
    db_user = opendas
    db_password = opendas
    db_name = opendas_data,opendas_config // If existing else no
    addons_path = ./addons,/home/opendas/workspace/opendas/opendas-addons

### Starting up

    /opt/openerp/odoo -c /etc/openerp-server.conf

<a href="http://localhost:8069/" target="_blank">=> Launch Odoo</a>