## Installation Steps

Oreka installation comprises of 2 mandatory components (orkaudio & orktrack)  & one optional component (orkweb)

## _Orkaudio_

OS Compatibility

| OS | Version  |  Variant | 
|--------------|----------|----------|
| Ubuntu  |  16.04 | Native Support  |  
| Debian  | 9  | Native Support  | 
| CentOS  | any  | Docker Support  |  
| Windows  | -  | Not Maintained |  


### Native Installation

1. Install daemontools and orkaudio

```bash
apt-get install daemontools daemontools-run
apt install ./orkaudio.deb
```
2. Configure `/etc/orkaudio/config.xml`

3. Start/Stop the `orkaudio` service

```bash
svc -u /etc/service/orkaudio #to-start
# Verify that is running using `ps aux | grep orkaudio`
svc -d /etc/service/orkaudio #to-stop
```

### Docker Based Installation

```bash
docker run -itd --net=host --restart=always --privileged=true -v /var/log/orkaudio:/var/log/orkaudio voiceip/orkaudio:latest
```

## _Orktrack_

Install orktrack using the following steps:

1. Install MySQL & Tomcat

```bash
apt-get install mysql-server-5.7 mysql-client-5.7
apt install tomcat8
```

2. Proceed with configuration

   Create the folder `/etc/oreka` and create the following files `database.hbm.xml` [example](https://github.com/voiceip/oreka/blob/master/orkbasej/src/resources/database.hbm.xml), `logging.properties` [example](https://github.com/voiceip/oreka/blob/master/orkbasej/src/resources/logging.properties),  `logging.xml` [example](https://github.com/voiceip/oreka/blob/master/orkbasej/src/resources/logging.xml), `orktrack.config.xml` [example](https://github.com/voiceip/oreka/blob/master/orktrack/orktrack.config.xml) and configure them as per your need. 

3. Deploy `orktrack.war` to tomcat ROOT folder, and restart tomcat.

## _Orkweb_

Install orkweb using the following steps:

[TODO]