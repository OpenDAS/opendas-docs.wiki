### What do you have to do? ###

1. Define your business procedures
2. Implement procedures on OpenDAS
3. Test procedures with 'static' and 'internal' data
4. Create connectors (in/out) for each software you want OpenDAS to connect to
5. Run your business in real-time

### Packages installation

**1 . Java 7 (JRE) required**[ => install](https://www.java.com/en/download/linux_manual.jsp)

    update-alternatives --config java (choose the oracle version)
**2. Java 7 (JDK) required**
    
    sudo su
    add-apt-repository ppa:webupd8team/java
    apt-get update
    apt-get install oracle-java7-installer
    update-alternatives --config java (choose the oracle version)
**3. Git**

```apt-get install git```
### OpenDAS Development Station
1. [ActiveMQ](https://github.com/ASPerience/opendas-docs/wiki/ActiveMQ)
2. <a href="https://help.ubuntu.com/community/PostgreSQL" target="_blank">PostgreSQL</a>
3. [OpenDAS Server](https://github.com/ASPerience/opendas-server/wiki)
4. [OpenDAS Client](https://github.com/ASPerience/opendas-client/wiki)
5. <a href="https://www.eclipse.org/downloads/" target="_blank">Eclipse</a>

**Optionals :**

1. <a href="https://www.talend.com/download/" target="_blank">Talend</a>
2. Odoo V8