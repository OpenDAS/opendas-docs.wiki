In order to configure OpenDAS for development or tests, you must install at least these parts:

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

```sudo apt-get install git```

**4. Ant**

```sudo apt-get install ant```

### OpenDAS Development Station
1. <a href="https://github.com/ASPerience/opendas-docs/wiki/ActiveMQ" target="_blank">ActiveMQ</a>
2. <a href="https://help.ubuntu.com/community/PostgreSQL" target="_blank">PostgreSQL</a>
3. <a href="https://github.com/ASPerience/opendas-server/wiki" target="_blank">OpenDAS Server</a>
4. <a href="https://github.com/ASPerience/opendas-client/wiki" target="_blank">OpenDAS Client</a>
5. <a href="https://www.eclipse.org/downloads/" target="_blank">Eclipse</a>

**Optionals :**

1. <a href="https://github.com/ASPerience/opendas-talend/wiki" target="_blank">Talend</a>
2. <a href="https://github.com/ASPerience/opendas-addons/wiki" target="_blank">Odoo V8</a>

### What do you have to do? ###

1. Define your business procedures
2. Implement procedures on OpenDAS
3. Test procedures with 'static' and 'internal' data
4. Create connectors (in/out) for each software you want OpenDAS to connect to
5. Run your business in real-time
