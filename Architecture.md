### Architecture ###

OpenDAS architecture is based on four components \:
* server which allows configuration of \:
    * stations
    * datas with static or intern type
    * EAN128 structures
    * consumers definition
    * universal driver transmission protocols 
* clients (also named "stations")
* message manager
* consumers (server is also a consumer)

Indeed, clients are graphical user interfaces based on a MVC architecture communicating with the OpenDAS server thanks to various requests managed with message manager (ActiveMQ).

![OpenDAS Architecture](http://www.opendas.org/wp-content/uploads/photo-gallery/thumb/OpenDAS%20architecture.png?date=2015-02-15%2008:41:19)



