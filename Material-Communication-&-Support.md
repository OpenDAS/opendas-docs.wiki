### Description

* Several protocols supported in acquisition :
    * RFID
    * RS232
    * TCP/IP
    * USB
    * Other interfaced protocols on dedicated cards 

* Throw events on peripheral
    * This feature allows associating a material or peripheral to a sequence. 
    * Two types of config material
        * Simple ( only on reception, not have transmit protocol)
            * Cumulative : group of received datas is handled
            ex : (s,t,r,i,n,g) = string , string is handled
            Not cumulative : each received data is handled separately
            ex : string1 is handled , string2 is handled , .. 
        * Configurable (never cumulative)
            * Emission
                specifies a string to send to material 
            * Reception (can be alone)
                Formating of datas received
                    specific syntax
                    compilable code 
            * Calcul
            compilable code to execute operation(s) on received datas
            first, calculed values must be added in mapMaterial on reception

![material communication and support](http://www.opendas.org/wp-content/uploads/photo-gallery/Material%20Communication%20Examples%20-%20V2%20(1).png?date=2015-02-15%2011:27:39)

