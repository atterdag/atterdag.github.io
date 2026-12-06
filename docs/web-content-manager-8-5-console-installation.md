# IBM Web Content Manager 8.5 Console Installation

*Installing IBM Web Content Manager 8.5.0.0 CF08 on WAS 8.5.5.7 using only commands*

*\*\*\* Contact Valdemar Lemche \<valdemar@lemche.net\> for latest version \*\*\**

# Environment Type (Mark with X):

| Production | Testing | Sandbox |
|------------|---------|---------|
|            |         | X       |

# Infrastructure Overview

*Fill out anything applicable, and add additional rows and tables if needed.*

## Configuration Details

### Users and groups:

#### General User Informations

| **Purpose**          | **User name**         | **Password** |
|----------------------|-----------------------|--------------|
| WAS Server ID        | wasadmin              | passw0rd     |
| Portal Administrator | wpsadmin              | passw0rd     |
| Kerberos SPN user    | krb_wcm85@EXAMPLE.LAN | passw0rd     |
| WAS Super user       | iscadmin              | passw0rd     |
| WAS runtime user     | was                   | *\[none\]*   |
| IHS runtime user     | ihs                   | *\[none\]*   |

#### General Group Informations

| **Purpose**           | **Group name** | **Members** |
|-----------------------|----------------|-------------|
| WAS Adminstrators     | wasadmins      | dilbert     |
| Portal Administrators | wpsadmins      | wasadmins   |
| WAS runtime group     | was            | was         |
| IHS runtime group     | ihs            | ihs         |

## Network Environment:

### Nodes:

| **Purpose** | **FQDN** | **Aliases** |
|----|----|----|
| Primary Portal Server and deployment manager, and Web Frontend | wcm85-1.example.com |  |
| Additional Portal Server, and Web Frontend | wcm85-2.example.com |  |
| Load Balancer | edge85-1.example.com |  |
| Load Balancer | edge85-2.example.com |  |
| Edge Cluster IP | wcm85.example.com |  |

### Domain Name System:

| DNS server 1:       | 172.16.226.20 |
|---------------------|---------------|
| DNS server 2:       |               |
| Domain name:        | example.com   |
| Domain search list: | example.com   |

### Networks:

| **Purpose** | **Public Interface** | **Heartbeat Interface** | **Backup Interface** |
|----|----|----|----|
| Network Address: | 172.16.226.0 |  |  |
| Netmask: | 255.255.255.0 |  |  |
| Gateway: | 172.16.226.254 |  |  |
| wcm85 | 172.16.226.70 |  |  |
| wcm85-1 | 172.16.226.71 |  |  |
| wcm85-2 | 172.16.226.72 |  |  |
| wcm85-1 | 172.16.226.88 |  |  |
| wcm85-2 | 172.16.226.89 |  |  |
| edge85-1 | 172.16.226.55 |  |  |
| edge85-2 | 172.16.226.56 |  |  |

## Database Servers:

### DB2:

| **Host name:** | db2.example.com |
|----|----|
| **Port:** | 50001 |
| **Server Instance username:** | db2inst1 |
| **Server Instance password:** | passw0rd |
| **Client Instance:** | N/A |
| **Client Instance user:** | N/A |
| **Client Instance user home directory:** | N/A |
| **JDBC String:** | jdbc:db2://db2.example.com:50001/WCM85DB:returnAlias=0; |
| **JDBC driver class path:** | /opt/ibm/db2/V10.5/java/db2jcc4.jar:/opt/ibm/db2/V10.5/java/db2jcc_license_cu.jar |
| **JDBC java class:** | com.ibm.db2.jcc.DB2Driver |
| **JDBC provider name:** | wpdbJDBC_db2 |
| **DB Configuration username:** | db2usr1 |
| **DB Configuration password:** | passw0rd |

#### Databases:

| **Datasource:** | **Database:** | **Schema:** | **User:** | **Password:** |
|-----------------|---------------|-------------|-----------|---------------|
| wpdbDS          | WCM85DB       | FDBKDB      | db2run1   | passw0rd      |
| wpdbDS          | WCM85DB       | LMDB        | db2run1   | passw0rd      |
| wpdbDS          | WCM85DB       | RELDB       | db2run1   | passw0rd      |
| wpdbDS          | WCM85DB       | COMMDB      | db2run1   | passw0rd      |
| wpdbDS          | WCM85DB       | CUSTDB      | db2run1   | passw0rd      |
| wpdbDS          | WCM85DB       | JCRDB       | db2run1   | passw0rd      |

### LDAP

| **LDAP host name:**                 | ldap.example.com               |
|-------------------------------------|--------------------------------|
| **LDAP port:**                      | 636                            |
| **LDAP Type**                       | IDS                            |
| **BaseDN:**                         | o=example                      |
| **Bind DN:**                        | uid=wpsbind,ou=users,o=example |
| **Bind DN Password:**               | passw0rd                       |
| **User Filter:**                    | (objectclass=inetOrgPerson)    |
| **Group Filter:**                   | (objectclass=groupOfNames)     |
| **WAS login attribute:**            | uid                            |
| **WAS group member attribute:**     | member                         |
| **WAS group member scope:**         | nested                         |
| **WAS group membership attribute:** | ibm-allGroups                  |
| **WAS group membership scope:**     | nested                         |

## WebSphere Application Server

### WAS Administrative Console

| **URL:**                    | http://wcm85-1.example.com:9060/admin |
|-----------------------------|---------------------------------------|
| **User account repository** | Federated repository                  |
| **Cell name:**              | wcm85-1Cell01                         |

### Clusters

**Name: PortalCluster**

wcm85-1Node01/WebSphere_Portal

wcm85-2Node01/WebSphere_Portal

### Nodes and servers

| **Server**          | **Node**             | **WAS Server**   |
|---------------------|----------------------|------------------|
| wcm85-1.example.com | wcm85-1CellManager01 | dmgr             |
| wcm85-1.example.com | wcm85-1Node01        | nodeagent        |
| wcm85-1.example.com | wcm85-1Node01        | WebSphere_Portal |
| wcm85-2.example.com | wcm85-2Node01        | nodeagent        |
| wcm85-2.example.com | wcm85-2Node01        | WebSphere_Portal |

### Server configurations

#### wcm85-1CellManager01/dmgr

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### wcm85-1Node01/nodeagent

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### wcm85-1Node01/WebSphere_Portal

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### wcm85-2Node01/nodeagent

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### wcm85-2Node01/WebSphere_Portal

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

### Server listening ports

#### wcm85-1CellManager01/dmgr

| **Port Name**                         | **Port** |
|---------------------------------------|----------|
| CELL_DISCOVERY_ADDRESS                | 7277     |
| BOOTSTRAP_ADDRESS                     | 9809     |
| IPC_CONNECTOR_ADDRESS                 | 9632     |
| SOAP_CONNECTOR_ADDRESS                | 8879     |
| ORB_LISTENER_ADDRESS                  | 9100     |
| SAS_SSL_SERVERAUTH_LISTENER_ADDRESS   | 9401     |
| CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS | 9402     |
| CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS | 9403     |
| WC_adminhost                          | 9060     |
| WC_adminhost_secure                   | 9043     |
| DCS_UNICAST_ADDRESS                   | 9352     |
| XDAGENT_PORT                          | 7060     |
| OVERLAY_UDP_LISTENER_ADDRESS          | 7060     |
| OVERLAY_TCP_LISTENER_ADDRESS          | 11006    |
| DataPowerMgr_inbound_secure           | 5555     |
| STATUS_LISTENER_ADDRESS               | 9420     |

#### wcm85-1Node01/nodeagent

| **Port Name**                         | **Port** |
|---------------------------------------|----------|
| BOOTSTRAP_ADDRESS                     | 2809     |
| ORB_LISTENER_ADDRESS                  | 9900     |
| CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS | 9202     |
| CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS | 9201     |
| DCS_UNICAST_ADDRESS                   | 9353     |
| NODE_DISCOVERY_ADDRESS                | 7272     |
| NODE_IPV6_MULTICAST_DISCOVERY_ADDRESS | 5001     |
| NODE_MULTICAST_DISCOVERY_ADDRESS      | 5000     |
| SAS_SSL_SERVERAUTH_LISTENER_ADDRESS   | 9901     |
| SOAP_CONNECTOR_ADDRESS                | 8878     |
| IPC_CONNECTOR_ADDRESS                 | 9629     |
| XDAGENT_PORT                          | 7062     |
| OVERLAY_TCP_LISTENER_ADDRESS          | 11004    |
| OVERLAY_UDP_LISTENER_ADDRESS          | 11003    |

#### wcm85-1Node01/WebSphere_Portal

| **Port Name**                         | **Port** |
|---------------------------------------|----------|
| BOOTSTRAP_ADDRESS                     | 10032    |
| SOAP_CONNECTOR_ADDRESS                | 10033    |
| ORB_LISTENER_ADDRESS                  | 10034    |
| SAS_SSL_SERVERAUTH_LISTENER_ADDRESS   | 10035    |
| CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS | 10036    |
| CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS | 10037    |
| WC_adminhost                          | 10038    |
| WC_defaulthost                        | 10039    |
| DCS_UNICAST_ADDRESS                   | 10040    |
| WC_adminhost_secure                   | 10041    |
| WC_defaulthost_secure                 | 10042    |
| SIP_DEFAULTHOST                       | 10043    |
| SIP_DEFAULTHOST_SECURE                | 10044    |
| OVERLAY_UDP_LISTENER_ADDRESS          | 10045    |
| OVERLAY_TCP_LISTENER_ADDRESS          | 10046    |
| IPC_CONNECTOR_ADDRESS                 | 10047    |
| SIB_ENDPOINT_ADDRESS                  | 10048    |
| SIB_ENDPOINT_SECURE_ADDRESS           | 10049    |
| SIB_MQ_ENDPOINT_ADDRESS               | 10050    |
| SIB_MQ_ENDPOINT_SECURE_ADDRESS        | 10051    |

#### wcm85-2Node01/nodeagent

| **Port Name**                         | **Port** |
|---------------------------------------|----------|
| BOOTSTRAP_ADDRESS                     | 2809     |
| ORB_LISTENER_ADDRESS                  | 9900     |
| CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS | 9202     |
| CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS | 9201     |
| DCS_UNICAST_ADDRESS                   | 9353     |
| NODE_DISCOVERY_ADDRESS                | 7272     |
| NODE_IPV6_MULTICAST_DISCOVERY_ADDRESS | 5001     |
| NODE_MULTICAST_DISCOVERY_ADDRESS      | 5000     |
| SAS_SSL_SERVERAUTH_LISTENER_ADDRESS   | 9901     |
| SOAP_CONNECTOR_ADDRESS                | 8878     |
| IPC_CONNECTOR_ADDRESS                 | 9629     |
| XDAGENT_PORT                          | 7062     |
| OVERLAY_TCP_LISTENER_ADDRESS          | 11004    |
| OVERLAY_UDP_LISTENER_ADDRESS          | 11003    |

#### wcm85-2Node01/WebSphere_Portal

| **Port Name**                         | **Port** |
|---------------------------------------|----------|
| BOOTSTRAP_ADDRESS                     | 10052    |
| SOAP_CONNECTOR_ADDRESS                | 10053    |
| ORB_LISTENER_ADDRESS                  | 10054    |
| SAS_SSL_SERVERAUTH_LISTENER_ADDRESS   | 10055    |
| CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS | 10056    |
| CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS | 10057    |
| WC_adminhost                          | 10058    |
| WC_defaulthost                        | 10059    |
| DCS_UNICAST_ADDRESS                   | 10060    |
| WC_adminhost_secure                   | 10061    |
| WC_defaulthost_secure                 | 10062    |
| SIP_DEFAULTHOST                       | 10063    |
| SIP_DEFAULTHOST_SECURE                | 10064    |
| OVERLAY_UDP_LISTENER_ADDRESS          | 10065    |
| OVERLAY_TCP_LISTENER_ADDRESS          | 10066    |
| IPC_CONNECTOR_ADDRESS                 | 10067    |
| SIB_ENDPOINT_ADDRESS                  | 10068    |
| SIB_ENDPOINT_SECURE_ADDRESS           | 10069    |
| SIB_MQ_ENDPOINT_ADDRESS               | 10070    |
| SIB_MQ_ENDPOINT_SECURE_ADDRESS        | 10071    |

### Security

#### LTPA (NB: LTPA cookie names are case sensitive):

| **Key location:** | /net/main/srv/common-setup/ltpa/example-ltpa.key |
|----|----|
| **Key password:** | passw0rd |
| **Domain:** | .example.com |
| **Interoperability mode:** | On |
| **LTPA V1 cookie name:** | LtpaToken |
| **LTPA V2 cookie name:** | LtpaToken2 |

#### SPNEGO

| **User account DN:** | cn=krb_wcm85,ou=Service Accounts,dc=example,dc=lan |
|----|----|
| **User account password:** | passw0rd |
| **Dynamically update SPNEGO:** | true |
| **Enable SPNEGO:** | true |
| **Allow fall back to application authentication mechanism:** | true |
| **Keytab file:** | /opt/IBM/WebSphere/spnego/krb_wcm85.keytab |
| **Kerberos configuration file:** | /opt/IBM/WebSphere/spnego/krb5.conf |
| **Service principal name:** | HTTP/wcm85.example.com@EXAMPLE.LAN |
| **Kerberos realm name:** | EXAMPLE.LAN |
| **Filter criteria:** | request-url!=/seedlist/authverify;request-url!=/seedlist/server;request-url!=/seedlist/myserver;request-url!=noSPNEGO |
| **Filter class:** |  |
| **SPNEGO not supported error page URL:** | http://wcm85.example.com/TAIRedirect.html |
| **NTLM token received error page URL:** | http://wcm85.example.com/TAIRedirect.html |
| **Trim Kerberos realm from principal name:** | true |
| **Enable delegation of Kerberos credentials:** | true |

#### VMM Federated repositories

| **Realm:** | ldap.example.com:636 |
|----|----|
| **Primary administrative user name (Server ID):** | uid=wasadmin,ou=users,o=example |
| **Server user identity** | Automatically generated server identity |
| **Use built-in repository** | No |

##### Federated repositories baseDN

| **WIM**   | **LDAP**  | **Repository Identifier**         |
|-----------|-----------|-----------------------------------|
| o=example | o=example | RepositoryID_ldap.example.com:636 |

### WebSphere Variables

Only different and changed compared to the default variables are listed.

| **Name** | **Value** | **Scope** |
|----|----|----|
| LOG_ROOT | /var/log/was/\${WAS_CELL_NAME} | Node=wcm85-1CellManager01 |
| LOG_ROOT | /var/log/was/\${WAS_CELL_NAME} | Node=wcm85-2Node01 |
| LOG_ROOT | /var/log/was/\${WAS_CELL_NAME} | Node=wcm85-1Node01 |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=wcm85-1CellManager01,Server=dmgr |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=wcm85-2UnmanagedNode,Server=webserver1 |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=wcm85-2Node01,Server=WebSphere_Portal |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=wcm85-1Node01,Server=WebSphere_Portal |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=wcm85-1UnmanagedNode,Server=webserver1 |

### IBM WebSphere Portal / IBM Web Content Management

| **Custom Portlets**     | TBD |
|-------------------------|-----|
| **Custom EARs**         | TBD |
| **Cache configuration** | TBD |

### Mail

| **Mail exchange host:** |     |
|-------------------------|-----|
| **MX user:**            |     |
| **MX user password:**   |     |

## IHS source keystores

### wcm85-1.example.com

| **Database:** | /opt/IBM/HTTPServer/conf/wcm85-1.example.com.kdb |
|---------------|--------------------------------------------------|
| **Password:** | passw0rd                                         |

### wcm85-2.example.com

| **Database:** | /opt/IBM/HTTPServer/conf/wcm85-2.example.com.kdb |
|---------------|--------------------------------------------------|
| **Password:** | passw0rd                                         |

## FTP Server

| **FTP URL:**                      |     |
|-----------------------------------|-----|
| **FTP User:**                     |     |
| **FTP User Password:**            |     |
| **FTP Server Home Directory:**    |     |
| **FTP Server Security Accounts:** |     |
| **Permissions:**                  |     |

## NFS Servers

### Installation files

| **URL:**         | files.example.com/srv            |
|------------------|----------------------------------|
| **Mount point:** | /net/files/srv (using automount) |

### Other files

| **URL:**         | main.example.com/srv            |
|------------------|---------------------------------|
| **Mount point:** | /net/main/srv (using automount) |

# Installation steps

## Common installations for all nodes

### OS preparation

**Server: wcm85-1 wcm85-2**

Remove 127.0.0.2 reference from local hosts file

```
sed -i 's/^127\.0\.0\.2/#127.0.0.2/g' /etc/hosts
```

**Server: wcm85-1 wcm85-2**

Mount NFS share with installation files to server.

```
mkdir -p /net/
mount 
```

**Server: wcm85-1 wcm85-2**

Increase “number of files open” limit:

```
cat >> /etc/security/limits.conf << EOT
root             soft   nofile           20000
root             hard   nofile           20000
EOT

logout
```

And log in again

**Server: wcm85-1 wcm85-2 wcm85-1 wcm85-2 edge85-1 edge85-2**

Use BASH!

```
bash
```

**Server: wcm85-1 wcm85-2**

If using WPARs, then ensure that WAS can install on AIX with WPAR:

```
export JAVA_COMPILER=NONE
```

**Server: wcm85-1 wcm85-2 wcm85-1 wcm85-2 edge85-1 edge85-2**

Setup an alias for l

```
alias l='ls -aFl'
```

### Installing IBM Installation Manager

**Server: wcm85-1 wcm85-2 wcm85-1 wcm85-2 edge85-1 edge85-2**

```
/net/files/srv/install/wcm/8500/SETUP/IIM/linux_x86_64/installc\
 -acceptLicense\
 -log /tmp/install-im1710-log.xml\
 -showVerboseProgress
```

**Server: wcm85-1 wcm85-2 wcm85-1 wcm85-2 edge85-1 edge85-2**

#### Add imcl to PATH

```
cat > /etc/profile.d/imcl_path.sh << EOF
#!/bin/sh
test \$UID -lt 100 && PATH=\${PATH}:/opt/IBM/InstallationManager/eclipse/tools
export PATH
EOF
. /etc/profile.d/imcl_path.sh
```

**Server: wcm85-1 wcm85-2 wcm85-1 wcm85-2 edge85-1 edge85-2**

#### Add imcl bash completion

#### wget -O /etc/bash_completion.d/imcl "https://raw.githubusercontent.com/atterdag/bash-completion-imcl/master/imcl"

#### . /etc/bash_completion.d/imcl

## Installing Web Content Manager prerequisite software

### Installing WebSphere Application Server 8.5.5 Fixpack 2

You can of course install the WAS, and SDK as a part of the WCM installation. You just have to extract all the images from the WP eAssembly into the same directory, and install the SETUP repository, and it will install all required repositories. However I want to break down the installation to show what components are required.

Furthermore this way you can actually install the latest WAS FP version before installing WP, but I'll show how to update WAS etc later in the guide.

#### Installing IBM WebSphere Application Server 8.5.5.2

**Server: wcm85-1 wcm85-2**

```
imcl install com.ibm.websphere.ND.v85\
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/AppServer\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -installFixes none\
 -log /tmp/install-was8552-log.xml\
 -nl en\
 -record /tmp/install-was8552-response.xml\
 -repositories /net/files/srv/install/wcm/8500/WAS8552\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

#### Installing IBM WebSphere SDK Java 7.0.6.1

Just to make it interesting for us, IBM decided to use a different versioning standard than the other WAS components (8.5.5.0, 8.5.5.1 etc)

**Server: wcm85-1 wcm85-2**

```
imcl install com.ibm.websphere.IBMJAVA.v70\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -installFixes none\
 -log /tmp/install-ibmjava7061-log.xml\
 -nl en\
 -record /tmp/install-ibmjava7061-response.xml\
 -repositories /net/files/srv/install/wcm/8500/IBMJAVA7\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

#### Install additional ifixes for WAS 8.5.5.2

Both iFixes have been included in fix pack 3 (ref http://www-01.ibm.com/support/docview.wss?uid=swg27036319), so unless you decide to *stay* on WAS 8.5.5.2, then you don't have to install these.

**Server: wcm85-1 wcm85-2**

```
imcl install 8.5.5.0-WS-WASProd-IFPI15756\
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/AppServer\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -log /tmp/install-was8552-IFPI15756-log.xml\
 -nl en\
 -record /tmp/install-was8552-IFPI15756-response.xml\
 -repositories /net/files/srv/install/wcm/8500/SETUP\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

**Server: wcm85-1 wcm85-2**

```
imcl install 8.5.5.2-WS-WAS-IFPI15581\
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/AppServer\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -log /tmp/install-was8552-IFPI15756-log.xml\
 -nl en\
 -record /tmp/install-was8552-IFPI15756-response.xml\
 -repositories /net/files/srv/install/wcm/8500/SETUP\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

### Installing DB2 Runtime Client 10.5.0.5

**Server: wcm85-1 wcm85-2**

```
/net/files/srv/install/db2wse/10503/linux64/server_r/db2_install -b /opt/ibm/db2/V10.5 -p RTCL && \
/net/files/srv/install/db2fps/10505/linux64/universal/installFixPack -b /opt/ibm/db2/V10.5 -n
```

## Base installation and configuration of primary Web Content Manager node

### Installing WebSphere Portal 8.5.0.0

**Server: wcm85-1**

#### Installing WebSphere Portal Server

Encrypt the password for the default Portal administrator

```
PORTAL_PASSWORD=$(imcl encryptString passw0rd)
```

*NB Please keep in mind that this password is ONLY used during installation, and will be deleted by the end of the installation. So there’s no need to use any complicated password here - It will only complicate the installation process, and give absolutely no value.*

```
imcl install com.ibm.websphere.PORTAL.SERVER.v85,ce.install,portal.binary,portal.profile\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -eclipseLocation /opt/IBM/WebSphere/PortalServer\
 -installFixes none\
 -log /tmp/install-wp8500-server-log.xml\
 -nl en\
 -record /tmp/install-wp8500-server-response.xml\
 -repositories /net/files/srv/install/wcm/8500/WP85_Server\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -properties user.import.profile=false,\
user.configengine.binaryLocation,,com.ibm.websphere.PORTAL.SERVER.v85=/opt/IBM/WebSphere/ConfigEngine,\
user.was.installLocation,,com.ibm.websphere.PORTAL.SERVER.v85=/opt/IBM/WebSphere/AppServer,\
user.wp.wasprofiles.location,,com.ibm.websphere.PORTAL.SERVER.v85=/opt/IBM/WebSphere/AppServer/profiles,\
user.cw.userid,,com.ibm.websphere.PORTAL.SERVER.v85=cwadmin,\
user.cw.password,,com.ibm.websphere.PORTAL.SERVER.v85=$PORTAL_PASSWORD,\
user.iim.currentlocale,,com.ibm.websphere.PORTAL.SERVER.v85=en,\
user.wp.base.offering,,com.ibm.websphere.PORTAL.SERVER.v85=portal.server,\
user.wp.hostname,,com.ibm.websphere.PORTAL.SERVER.v85=wcm85-1.example.com,\
user.wp.cellname,,com.ibm.websphere.PORTAL.SERVER.v85=wcm85-1Node01,\
user.wp.nodename,,com.ibm.websphere.PORTAL.SERVER.v85=wcm85-1Node01,\
user.wp.userid,,com.ibm.websphere.PORTAL.SERVER.v85=wpsadmin_local,\
user.wp.password,,com.ibm.websphere.PORTAL.SERVER.v85=$PORTAL_PASSWORD,\
user.wp.profilename,,com.ibm.websphere.PORTAL.SERVER.v85=wp_profile,\
user.wp.custom.contextroot,,com.ibm.websphere.PORTAL.SERVER.v85=wps,\
user.wp.custom.defaulthome,,com.ibm.websphere.PORTAL.SERVER.v85=portal,\
user.wp.custom.personalhome,,com.ibm.websphere.PORTAL.SERVER.v85=myportal,\
user.wp.starting.port,,com.ibm.websphere.PORTAL.SERVER.v85=10012,\
user.wp.profilepath,,com.ibm.websphere.PORTAL.SERVER.v85=/opt/IBM/WebSphere/wp_profile\
 -showVerboseProgress
```

**Server: wcm85-1**

#### Install Web Content Manager 8.5 license

Kill the WebSphere_Portal server:

```
/opt/IBM/WebSphere/wp_profile/bin/stopServer.sh WebSphere_Portal -username wpsadmin_local -password passw0rd
```

Install license

```
imcl install com.ibm.websphere.PORTAL.WCM.v85,enable.upsell\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -eclipseLocation /opt/IBM/WebSphere/PortalServer\
 -installFixes none\
 -log /tmp/install-wcm8500-log.xml\
 -nl en\
 -record /tmp/install-wcm8500-response.xml\
 -repositories /net/files/srv/install/wcm/8500/WP85_WCM\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

Configure WCM authoring portlet

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh configure-wcm-authoring -DPortalAdminPwd=passw0rd -DWasUserid=wpsadmin_local -DWasPassword=passw0rd
```

**Server: wcm85-1**

#### Post installation steps

Prepare wkplc properties files

```
cp /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc.properties /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc.properties.initial
sed -i 's/^WasPassword=$/WasPassword=passw0rd/g' /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc.properties
sed -i 's/^PortalAdminPwd=$/PortalAdminPwd=passw0rd/g' /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc.properties
echo PWordDelete=false >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc.properties
```

### Installing WebSphere Portal 8.5.0.0 CF04

You can of course also install the latest CF here, but I'll do that later in the guide, so you can see the difference between installing a CF before creating a cluster, i.e. standalone, how to install a CF before creating a profile, and how to install a CF on a running cluster.

**Server: wcm85-1**

Kill the WebSphere_Portal server:

```
/opt/IBM/WebSphere/wp_profile/bin/stopServer.sh WebSphere_Portal -username wpsadmin_local -password passw0rd
/opt/IBM/WebSphere/AppServer/profiles/cw_profile/bin/stopServer.sh server1 -username cwadmin -password passw0rd
```

**Server: wcm85-1**

Installing CF04

```
imcl install com.ibm.websphere.PORTAL.SERVER.v85\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -log /tmp/install-wp8500cf04-log.xml\
 -nl en\
 -record /tmp/install-wp8500cf04-response.xml\
 -repositories /net/files/srv/install/wpcfs/8500cf04/server\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -properties \
user.wp.portal.userid,,com.ibm.websphere.PORTAL.SERVER.v85=wpsadmin_local,\
user.wp.portal.password,,com.ibm.websphere.PORTAL.SERVER.v85=$PORTAL_PASSWORD,\
user.wp.was.userid,,com.ibm.websphere.PORTAL.SERVER.v85=wpsadmin_local,\
user.wp.was.password,,com.ibm.websphere.PORTAL.SERVER.v85=$PORTAL_PASSWORD\
 -showVerboseProgress
```

**Server: wcm85-1**

Completing the CF04 installation

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh PRE-APPLY-FIX && \
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh APPLY-FIX -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd && \
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh action-update-wcm-extensions -DWasPassword=passw0rd-DPortalAdminPwd=passw0rd
```

### Create a milestone backup

**Server: wcm85-1**

```
/opt/IBM/WebSphere/wp_profile/bin/stopServer.sh WebSphere_Portal -username wpsadmin_local -password passw0rd
```

**Server: wcm85-1**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/00_portal_installed_and_updated_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
```

### Configure database

**Server: wcm85-1**

#### Backup the configuration files

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh  -DWasPassword=passw0rd backup-property-files-for-dbxfer -DWasPassword="passw0rd"
```

**Server: db2**

#### Create DB2 users, and group

Define DB group, and user names in variables (its just easier than search'n'replace)

```
export HISTCONTROL=ignoreboth

export dba_ID=db2adm1
 export dba_pwd=passw0rd
export configID=db2usr1
 export config_pwd=passw0rd
export run_ID=db2run1
 export run_pwd=passw0rd

export base_config_group=wcm_base_config_users
export jcr_config_group=wcm_jcr_config_users
export pzn_config_group=wcm_pzn_config_users

export base_runtime_group=wcm_base_runtime_users
export jcr_runtime_group=wcm_jcr_runtime_users
export pzn_runtime_group=wcm_pzn_runtime_users
```

Create DB2 users

```
useradd -m -g users -G video,dialout $dba_ID
echo $dba_pwd | passwd --stdin $dba_ID
useradd -m -g users -G video,dialout $configID
echo $config_pwd | passwd --stdin $configID
useradd -m -g users -G video,dialout $run_ID
echo $run_pwd | passwd --stdin $run_ID
```

Create some DB2 groups, and add the users above to them

```
groupadd $base_config_group
groupadd $jcr_config_group
groupadd $pzn_config_group

groupadd $base_runtime_group
groupadd $jcr_runtime_group
groupadd $pzn_runtime_group

groupmod -A $configID $base_config_group
groupmod -A $configID $jcr_config_group
groupmod -A $configID $pzn_config_group

groupmod -A $run_ID $base_runtime_group
groupmod -A $run_ID $jcr_runtime_group
groupmod -A $run_ID $pzn_runtime_group
```

**Server: db2**

#### Configure DB2 instance

```
su - $dba_ID
```

You need to set the user, and group variables again since you changed user.

```
export HISTCONTROL=ignoreboth

export dba_ID=db2adm1
 export dba_pwd=passw0rd
export configID=db2usr1
 export config_pwd=passw0rd
export run_ID=db2run1
 export run_pwd=passw0rd

export base_config_group=wcm_base_config_users
export jcr_config_group=wcm_jcr_config_users
export pzn_config_group=wcm_pzn_config_users

export base_runtime_group=wcm_base_runtime_users
export jcr_runtime_group=wcm_jcr_runtime_users
export pzn_runtime_group=wcm_pzn_runtime_users
```

Set general instance configuration.

```
db2set DB2COMM=TCPIP
db2set DB2_EVALUNCOMMITTED=YES
db2set DB2_INLIST_TO_NLJN=YES
db2 "UPDATE DBM CFG USING sheapthres 0"
```

*Don't logout from the DB2 instance user yet!*

**Server: db2**

#### Create DB2 databases

##### If using a single database for all 6 database domains:

```
export dbname=WCM85DB

db2 "CREATE DB $dbname using codeset UTF-8 territory us PAGESIZE 8192"
db2 "UPDATE DB CFG FOR $dbname USING locktimeout 30"
db2 "CONNECT TO $dbname"
db2 "GRANT DBADM, SECADM ON DATABASE TO USER $dba_ID"
db2 "CONNECT RESET"

db2 "CONNECT TO $dbname"
db2 "CREATE BUFFERPOOL ICMLSFREQBP4 SIZE 1000 AUTOMATIC PAGESIZE 4K"
db2 "CREATE BUFFERPOOL ICMLSVOLATILEBP4 SIZE 16000 AUTOMATIC PAGESIZE 4K"
db2 "CREATE BUFFERPOOL ICMLSMAINBP32 SIZE 16000 AUTOMATIC PAGESIZE 32K"
db2 "CREATE BUFFERPOOL CMBMAIN4 SIZE 1000 AUTOMATIC PAGESIZE 4K"
db2 "CREATE REGULAR TABLESPACE ICMLFQ32 PAGESIZE 32K BUFFERPOOL ICMLSMAINBP32"
db2 "CREATE REGULAR TABLESPACE ICMLNF32 PAGESIZE 32K BUFFERPOOL ICMLSMAINBP32"
db2 "CREATE REGULAR TABLESPACE ICMVFQ04 PAGESIZE 4K BUFFERPOOL ICMLSVOLATILEBP4"
db2 "CREATE REGULAR TABLESPACE ICMSFQ04 PAGESIZE 4K BUFFERPOOL ICMLSFREQBP4"
db2 "CREATE REGULAR TABLESPACE CMBINV04 PAGESIZE 4K BUFFERPOOL CMBMAIN4"
db2 "CREATE SYSTEM TEMPORARY TABLESPACE ICMLSSYSTSPACE32 PAGESIZE 32K BUFFERPOOL ICMLSMAINBP32"
db2 "CREATE SYSTEM TEMPORARY TABLESPACE ICMLSSYSTSPACE4 PAGESIZE 4K BUFFERPOOL ICMLSVOLATILEBP4"
db2 "CREATE USER TEMPORARY TABLESPACE ICMLSUSRTSPACE4 PAGESIZE 4K BUFFERPOOL ICMLSVOLATILEBP4"
db2 "DISCONNECT $dbname"
db2 "TERMINATE"
db2 "UPDATE DB CFG FOR $dbname USING logfilsiz 16000"
db2 "UPDATE DB CFG FOR $dbname USING logprimary 20"
db2 "UPDATE DB CFG FOR $dbname USING logsecond 50"
db2 "UPDATE DB CFG FOR $dbname USING logbufsz 500"
db2 "UPDATE DB CFG FOR $dbname USING DFT_QUERYOPT 2"

cat > /tmp/SetupDB2Database.sql << EOF
CONNECT TO $dbname USER $dba_ID USING $dba_pwd;
CREATE SCHEMA release AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $base_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $base_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA release TO GROUP $base_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $base_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_config_group;
GRANT CONNECT ON DATABASE TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $base_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_runtime_group;
CONNECT RESET;

CONNECT TO $dbname USER $dba_ID USING $dba_pwd;
CREATE SCHEMA community AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $base_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $base_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA community TO GROUP $base_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $base_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_config_group;
GRANT CONNECT ON DATABASE TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $base_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_runtime_group;
CONNECT RESET;

CONNECT TO $dbname USER $dba_ID USING $dba_pwd;
CREATE SCHEMA customization AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $base_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $base_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA customization TO GROUP $base_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $base_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_config_group;
GRANT CONNECT ON DATABASE TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $base_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_runtime_group;
CONNECT RESET;

CONNECT TO $dbname USER $dba_ID USING $dba_pwd;
CREATE SCHEMA jcr AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $jcr_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $jcr_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA jcr TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $jcr_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE ICMLFQ32 TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE ICMLNF32 TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE ICMVFQ04 TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE ICMSFQ04 TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE CMBINV04 TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE ICMLSUSRTSPACE4 TO GROUP $jcr_config_group;
GRANT CONNECT ON DATABASE TO GROUP $jcr_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $jcr_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $jcr_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $jcr_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $jcr_runtime_group;
CONNECT RESET;

CONNECT TO $dbname USER $dba_ID USING $dba_pwd;
CREATE SCHEMA feedback AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $pzn_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $pzn_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA feedback TO GROUP $pzn_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $pzn_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $pzn_config_group;
GRANT CONNECT ON DATABASE TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $pzn_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $pzn_runtime_group;
CONNECT RESET;

CONNECT TO $dbname USER $dba_ID USING $dba_pwd;
CREATE SCHEMA likeminds AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $pzn_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $pzn_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA likeminds TO GROUP $pzn_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $pzn_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $pzn_config_group;
GRANT CONNECT ON DATABASE TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $pzn_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $pzn_runtime_group;
CONNECT RESET;
EOF
db2 -tvf /tmp/SetupDB2Database.sql
```

##### If using individual database for each DB domain

Define database name variables:

```
WPREL=WPREL
WPCOMM=WPCOMM
WPCUST=WPCUST
WPJCR=WPJCR
WPFDBK=WPFDBK
WPLM=WPLM

for dbname in {$WPREL,$WPCOMM,$WPCUST,$WPJCR,$WPFDBK,$WPLM}; do
 db2 "CREATE DB $dbname  using codeset UTF-8 territory us PAGESIZE 8192"
 db2 "UPDATE DB CFG FOR $dbname  USING locktimeout 30"
 db2 "CONNECT TO $dbname"
 db2 "GRANT DBADM, SECADM ON DATABASE TO USER $dba_ID"
 db2 "CONNECT RESET"
done

db2 "CONNECT TO $WPJCR USER $dba_ID USING $dba_pwd"
db2 "CREATE BUFFERPOOL ICMLSFREQBP4 SIZE 1000 AUTOMATIC PAGESIZE 4K"
db2 "CREATE BUFFERPOOL ICMLSVOLATILEBP4 SIZE 16000 AUTOMATIC PAGESIZE 4K"
db2 "CREATE BUFFERPOOL ICMLSMAINBP32 SIZE 16000 AUTOMATIC PAGESIZE 32K"
db2 "CREATE BUFFERPOOL CMBMAIN4 SIZE 1000 AUTOMATIC PAGESIZE 4K"
db2 "CREATE REGULAR TABLESPACE ICMLFQ32 PAGESIZE 32K BUFFERPOOL ICMLSMAINBP32"
db2 "CREATE REGULAR TABLESPACE ICMLNF32 PAGESIZE 32K BUFFERPOOL ICMLSMAINBP32"
db2 "CREATE REGULAR TABLESPACE ICMVFQ04 PAGESIZE 4K BUFFERPOOL ICMLSVOLATILEBP4"
db2 "CREATE REGULAR TABLESPACE ICMSFQ04 PAGESIZE 4K BUFFERPOOL ICMLSFREQBP4"
db2 "CREATE REGULAR TABLESPACE CMBINV04 PAGESIZE 4K BUFFERPOOL CMBMAIN4"
db2 "CREATE SYSTEM TEMPORARY TABLESPACE ICMLSSYSTSPACE32 PAGESIZE 32K BUFFERPOOL ICMLSMAINBP32"
db2 "CREATE SYSTEM TEMPORARY TABLESPACE ICMLSSYSTSPACE4 PAGESIZE 4K BUFFERPOOL ICMLSVOLATILEBP4"
db2 "CREATE USER TEMPORARY TABLESPACE ICMLSUSRTSPACE4 PAGESIZE 4K BUFFERPOOL ICMLSVOLATILEBP4"
db2 "DISCONNECT $WPJCR"
db2 "TERMINATE"
db2 "UPDATE DB CFG FOR $WPJCR USING logfilsiz 16000"
db2 "UPDATE DB CFG FOR $WPJCR USING logprimary 20"
db2 "UPDATE DB CFG FOR $WPJCR USING logsecond 50"
db2 "UPDATE DB CFG FOR $WPJCR USING logbufsz 500"
db2 "UPDATE DB CFG FOR $WPJCR USING DFT_QUERYOPT 2"

cat > /tmp/SetupDB2Database.sql << EOF
CONNECT TO $WPREL USER $dba_ID USING $dba_pwd;
CREATE SCHEMA release AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $base_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $base_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA release TO GROUP $base_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $base_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_config_group;
GRANT CONNECT ON DATABASE TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $base_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_runtime_group;
CONNECT RESET;

CONNECT TO $WPCOMM USER $dba_ID USING $dba_pwd;
CREATE SCHEMA community AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $base_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $base_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA community TO GROUP $base_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $base_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_config_group;
GRANT CONNECT ON DATABASE TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $base_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_runtime_group;
CONNECT RESET;

CONNECT TO $WPCUST USER $dba_ID USING $dba_pwd;
CREATE SCHEMA customization AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $base_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $base_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA customization TO GROUP $base_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $base_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_config_group;
GRANT CONNECT ON DATABASE TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $base_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_runtime_group;
CONNECT RESET;

CONNECT TO $WPJCR USER $dba_ID USING $dba_pwd;
CREATE SCHEMA jcr AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $jcr_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $jcr_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA jcr TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $jcr_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE ICMLFQ32 TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE ICMLNF32 TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE ICMVFQ04 TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE ICMSFQ04 TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE CMBINV04 TO GROUP $jcr_config_group;
GRANT USE OF TABLESPACE ICMLSUSRTSPACE4 TO GROUP $jcr_config_group;
GRANT CONNECT ON DATABASE TO GROUP $jcr_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $jcr_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $jcr_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $jcr_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $jcr_runtime_group;
CONNECT RESET;

CONNECT TO $WPFDBK USER $dba_ID USING $dba_pwd;
CREATE SCHEMA feedback AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $pzn_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $pzn_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA feedback TO GROUP $pzn_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $pzn_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $pzn_config_group;
GRANT CONNECT ON DATABASE TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $pzn_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $pzn_runtime_group;
CONNECT RESET;

CONNECT TO $WPLM USER $dba_ID USING $dba_pwd;
CREATE SCHEMA likeminds AUTHORIZATION $configID;
COMMIT;
GRANT CONNECT, CREATETAB ON DATABASE TO GROUP $pzn_config_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSH200 TO GROUP $pzn_config_group;
GRANT ALTERIN, CREATEIN, DROPIN ON SCHEMA likeminds TO GROUP $pzn_config_group;
GRANT USE OF TABLESPACE USERSPACE1 TO GROUP $pzn_config_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $pzn_config_group;
GRANT CONNECT ON DATABASE TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $pzn_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $pzn_runtime_group;
CONNECT RESET;
EOF
db2 -tvf /tmp/SetupDB2Database.sql
```

**Server: wcm85-1**

#### Copy DB JCR collation files from Portal Server to DB server

```
scp /opt/IBM/WebSphere/PortalServer/jcr/wp.content.repository.install/lib/wp.content.repository.install.jar db2.example.com:/tmp && \
scp /opt/IBM/WebSphere/wp_profile/PortalServer/jcr/config/registerCollationUDFTemplate.sql db2.example.com:/tmp
```

**Server: db2**

#### Configure JCR collation on DB server

```
su - $dba_ID 
```

NB: Either "WCM85DB" or "WPJCR" depending if using a single or multiple DBs

```
export jcrdbname=WCM85DB

export HISTCONTROL=ignoreboth
export dba_ID=db2adm1
 export dba_pwd=passw0rd
export configID=db2usr1

cd ~/sqllib/function && \
~/sqllib/java/jdk64/bin/jar -xvf /tmp/wp.content.repository.install.jar icm/CollationUDF.class && \
cat /tmp/registerCollationUDFTemplate.sql | sed 's/<SCHEMA>/jcr/g' > registerCollationUDFTemplate.sql && \
db2 CONNECT TO $jcrdbname USER $dba_ID USING $dba_pwd && \ 
db2 -tvf registerCollationUDFTemplate.sql && \
db2 terminate && \
db2 force application all && \
db2stop && \
db2start  && \
db2 CONNECT TO $jcrdbname USER $dba_ID USING $dba_pwd && \ 
db2 "values jcr.sortkeyj('abc','en')" && \
db2 "DISCONNECT $jcrdbname" && \
db2 "TERMINATE"
```

**Server: wcm85-1**

#### Enable JCR collation support in WebSphere Portal

```
cat > /tmp/enable_jcr_collation.py << EOF
def setResourceEnvironmentProviderProperty(id, name, value):
  print 'Setting resource environment provider on ' + id + ' - name: ' + name + ', value: ' + value
  j2eePropertySetId = AdminConfig.getid(id + 'J2EEResourcePropertySet//')
  j2eePropertyIds = AdminConfig.list('J2EEResourceProperty', j2eePropertySetId)
  if len(j2eePropertyIds) > 0:
    j2eePropertyIds = j2eePropertyIds.splitlines()
    for j2eePropertyId in j2eePropertyIds:
      j2eePropertyName = AdminConfig.showAttribute(j2eePropertyId, 'name')
      if j2eePropertyName == name:
        AdminConfig.modify(j2eePropertyId, [['value', value]])
        return
  AdminConfig.create('J2EEResourceProperty', j2eePropertySetId, [['name', name], ['value', value]])
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/JCR ConfigService PortalContent/', 'jcr.query.collation.db2.enabled', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/JCR ConfigService PortalContent/', 'jcr.query.collation.en', 'en')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/JCR ConfigService PortalContent/', 'jcr.query.collation.sv', 'sv')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/JCR ConfigService PortalContent/', 'jcr.query.collation.zh', 'zh')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/JCR ConfigService PortalContent/', 'jcr.query.collation.de', 'de')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/JCR ConfigService PortalContent/', 'jcr.query.collation.da', 'da')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/JCR ConfigService PortalContent/', 'jcr.query.collation.hu', 'hu')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/JCR ConfigService PortalContent/', 'jcr.query.collation.jp', 'jp')
print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/wp_profile/bin/wsadmin.sh -lang jython -username wpsadmin_local -password passw0rd -f /tmp/enable_jcr_collation.py
```

**Server: wcm85-1**

#### Prepare Portal configuration files for DB transfer

Backup properties files

```
cp /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_dbdomain.properties /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_dbdomain.properties.before_db_transfer
cp /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_dbtype.properties /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_dbtype.properties.before_db_transfer
```

Define DB drivers

```
echo "db2.DbLibrary=/opt/ibm/db2/V10.5/java/db2jcc4.jar:/opt/ibm/db2/V10.5/java/db2jcc_license_cu.jar" > /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

Define DB type,  as well the users, and passwords used to connect

```
export HISTCONTROL=ignoreboth
export dba_ID=db2adm1
 export dba_pwd=passw0rd
export configID=db2usr1
 export config_pwd=passw0rd
export run_ID=db2run1
 export run_pwd=passw0rd
export dbname=WCM85DB

for dbdomain in {feedback,likeminds,release,community,customization,jcr}; do
 echo "${dbdomain}.DbType=db2" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbUser=$configID" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbPassword=$config_pwd" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbRuntimeUser=$run_ID" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbRuntimePassword=$run_pwd" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DBA.DbUser=$dba_ID" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DBA.DbPassword=$dba_pwd" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
done
```

##### If using the same database for all DB domains - Define DB connection properties

```
export dbname=WCM85DB

for dbdomain in {feedback,likeminds,release,community,customization,jcr}; do
 echo "${dbdomain}.DbType=db2" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbName=$dbname" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbUrl=jdbc:db2://db2.example.com:50001/$dbname:returnAlias=0;" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
done
```

##### If using individual database for each DB domain - Define DB connection properties

```
for dbdomain in {feedback,likeminds,release,community,customization,jcr}; do
 case "$dbdomain" in
  feedback)
   dbname=WPFDBK
   dsname=wpfdbkdbDS
   ;;
  likeminds)
   dbname=WPLM
   dsname=wplmdbDS
   ;;
  release)
   dbname=WPREL
   dsname=wpreldbDS
   ;;
  community)
   dbname=WPCOMM
   dsname=wpcommdbDS
   ;;
  customization)
   dbname=WPCUST
   dsname=wpcustdbDS
   ;;
  jcr)
   dbname=WPJCR
   dsname=wpjcrdbDS
   ;;
 esac
 echo "${dbdomain}.DbName=${dbname}" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbUrl=jdbc:db2://db2.example.com:50001/${dbname}:returnAlias=0;" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DataSourceName=$dsname" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
done
```

##### Ensure that WAS, and Portal credentials are present in the parent properties files

```
echo "WasUserid=wpsadmin_local" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
echo "WasPassword=passw0rd" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
echo "PortalAdminId=wpsadmin_local" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
echo "PortalAdminPwd=passw0rd" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

##### Sort the parent properties file to make it more human readable

```
mv /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties.tmp
sort /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties.tmp > /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
rm -f /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties.tmp
```

**Server: wcm85-1**

#### Validate database connection properties

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" validate-database validate-database-environment
```

**Server: wcm85-1**

#### Stop Portal

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" stop-portal-server
```

**Server: wcm85-1**

#### Transfer database to DB2

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"   -DTransferDomainList=feedback,likeminds,release,community,customization,jcr database-transfer enable-profiles-check-managed package-profiles
```

**Server: db2**

#### Apply GRANTs to DB(s)

```
export dba_ID=db2adm1
su - $dba_ID
```

##### If using a single database

```
WPREL=WCM85DB
WPCOMM=WCM85DB
WPCUST=WCM85DB
WPJCR=WCM85DB
WPFDBK=WCM85DB
WPLM=WCM85DB
```

##### If using multiple databases

```
WPREL=WPREL
WPCOMM=WPCOMM
WPCUST=WPCUST
WPJCR=WPJCR
WPFDBK=WPFDBK
WPLM=WPLM
```

##### Create, and run GRANT script

```
export HISTCONTROL=ignoreboth

export dba_ID=db2adm1
 export dba_pwd=passw0rd

export base_config_group=wp_base_config_users
export jcr_config_group=wp_jcr_config_users
export pzn_config_group=wp_pzn_config_users
export base_runtime_group=wp_base_runtime_users
export jcr_runtime_group=wp_jcr_runtime_users
export pzn_runtime_group=wp_pzn_runtime_users

cat > /tmp/GrantDB2RuntimeUserPrivileges.sql << EOF
CONNECT TO $WPREL USER $dba_ID USING $dba_pwd;
GRANT CONNECT ON DATABASE TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $base_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.ACL TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.ACL_ENTRY TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.ACTION_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.ACTION_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.ACTION_SET TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.ACTION_SET_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.APP_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.APP_DESC_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.APP_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.AUTH_LEVEL TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.CLIENT_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.CLIENT_DESC_CAPS TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.COMP_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.COMP_INST_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.COMP_INST_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.COMP_INST_DRAFT_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.COMP_INST_DRAFT_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.COMP_INST_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.CONTENT_MAPPING TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.CONTENT_MAPPING_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.CP_FILTER_DATA TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.CP_FILTER_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.CRED_SEGMENT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.CRED_SLOT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.CRED_SLOT_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.DEVICE_CLASS_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.DEVICE_CLASS_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.EVT_HANDLER TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.EVT_INTERFACE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LANG_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LANG_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LNK_PAGE_DC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LNK_PAGE_DC_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LNK_PAGE_PORT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LNK_PAGE_PORT_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LNK_RES_TYPE_AS TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LNK_RES_TYPE_RES TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LNK_RESTYPE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LNK_THEME_SKIN TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LNK_USER_ROLE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.LNK_USER_ROLE_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.MARKUP_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.MARKUP_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_CONFIG TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_CONFIG_VAR TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_COOKIE_RULE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_COOKIE_RULE_CN TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_COOKIE_RULE_TR TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_MAPPING TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_MAPPING_IP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_MAPPING_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_POLICY TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_POLICY_AM TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_POLICY_FC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_POLICY_HD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_POLICY_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.OUTBOUND_POLICY_MT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_ACT_ASC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_ACT_ASC_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_ACT_ASC_DRAFT_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_ACT_ASC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_INST_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_INST_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_INST_DRAFT_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_INST_DRAFT_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_INST_DRAFT_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_INST_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_INST_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_LAYOUT_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_LAYOUT_DESC_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_LAYOUT_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PAGE_LAYOUT_DESC_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PCM_DIALOG TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PCM_DIALOG_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PCM_DIALOG_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PCM_TRANSITION TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PCM_TRANSITION_ENDPOINT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PCM_TRANSITION_ENDPOINT_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PCM_TRANSITION_ENDPOINT_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PCM_TRANSITION_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PCM_TRANSITION_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_ACT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_ACT_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_ACT_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_ACT_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_DESC_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_DESC_PREF TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_INST_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_INST_DRAFT_PREF TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_INST_PREF TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_PARM TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_PARM_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_PROP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_PROP_ALIAS TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_PROP_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_WIRE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_WIRE_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_WIRE_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_WIRE_DRAFT_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_WIRE_DRAFT_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_WIRE_DRAFT_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_WIRE_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORT_WIRE_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORTAL_URL TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PORTAL_URL_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PROT_RES TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PROT_RES_DEP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PROT_RES_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PSE_CATEGORY TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PSE_CATEGORY_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PSE_CATEGORY_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PSE_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PSE_DESC_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PSE_SOURCE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PSE_SOURCE_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PSE_SOURCE_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PUB_REND_PARM TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PUB_REND_PARM_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.PUB_REND_PARM_QN TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.RES_TYPE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.RES_TYPE_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.ROLE_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.ROLE_INST_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SEARCH_REG TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SEARCH_REG_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SERV_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SERV_DESC_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SERV_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SERV_DESC_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SERV_DESC_PREF TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SERVER_INFO TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SERVER_INFO_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SERVER_INFO_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SKIN_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SKIN_DESC_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SKIN_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.SKIN_DESC_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.THEME_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.THEME_DESC_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.THEME_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.THEME_DESC_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.UNIQUE_NAME TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.UNIQUE_NAME_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.URL_MAP_CTX TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.URL_MAP_CTX_LBLS TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.USER_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.USER_DESC_STATE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.VANITY_URL TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.VANITY_URL_DRAFT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.VAULT_DATA TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.VAULT_RESOURCES TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.VP_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.VP_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WEB_MOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WEB_MOD_UATTR TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WF_DATA TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WF_DEF TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WF_DEF_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WF_TP_MAPPING TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WF_TP_MAPPING_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WP_SEARCH_REG TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WPS_SCDLMGR TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WPS_SCDLMPR TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WPS_SCDTASK TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WPS_SCDTREG TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WSRP_PROD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WSRP_PROD_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WSRP_PROD_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WSRP_PROD_PORT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE release.WSRP_PROD_UATTR TO GROUP $base_runtime_group;


CONNECT RESET;
CONNECT TO $WPCUST USER $dba_ID USING $dba_pwd;
GRANT CONNECT ON DATABASE TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $base_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.ACL TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.ACL_ENTRY TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.AUTH_LEVEL TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CATA TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CATA_ENTRY TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CATA_ENTRY_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CATA_ENTRY_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CATA_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CATE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CATE_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.COMP_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.COMP_INST_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.COMP_INST_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CONTACTS_GROUP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CONTACTS_MEMBER TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CONTACTS_MEMBER_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CONTENT_MAPPING TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CP_RESOURCE_RATING TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CP_RESOURCE_TAG TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CRED_SEGMENT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CRED_SLOT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.CRED_SLOT_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.LNK_MEMBER_GROUP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.LNK_USER_ROLE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PAGE_ACT_ASC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PAGE_ACT_ASC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PAGE_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PAGE_INST_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PAGE_INST_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PAGE_INST_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_ACT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_ACT_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_ACT_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_ACT_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_INST_PREF TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_PARM TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_PARM_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_PROP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_PROP_ALIAS TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_PROP_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_WIRE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_WIRE_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_WIRE_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PORT_WIRE_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PROT_RES TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.PROT_RES_DEP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.ROLE_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.UNIQUE_NAME TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.VAULT_DATA TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE customization.VAULT_RESOURCES TO GROUP $base_runtime_group;


CONNECT RESET;
CONNECT TO $WPCOMM USER $dba_ID USING $dba_pwd;
GRANT CONNECT ON DATABASE TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $base_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $base_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.ACL TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.ACL_ENTRY TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_APP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_APP_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_APP_METADATA TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_APP_WIRE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_BC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_BC_META_WIRE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_BC_METADATA TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_BC_VAR TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_BC_WIRE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_CATEGORY TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_CATEGORY_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_PARM TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_PARM_BCMD_WIRE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_PARM_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_RSTR_PT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_TEMP_METADATA TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_TEMPLATE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_TEMPLATE_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_TEMPLATE_ZIP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_TFOLDER TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_TFOLDER_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AI_WIRE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.APP_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.APP_DESC_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.APP_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.AUTH_LEVEL TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.COMP_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.COMP_INST_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.COMP_INST_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.CONTENT_MAPPING TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.CP_CATEGORY TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.CP_CUSTOMRESOURCE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.CP_RESOURCE_RATING TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.CP_RESOURCE_TAG TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.CP_RESOURCE_UPDATED TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.HASHED_BLOB TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.LNK_USER_ROLE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.LOC_DATA TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.LOC_DATA_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PAGE_ACT_ASC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PAGE_ACT_ASC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PAGE_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PAGE_INST_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PAGE_INST_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PAGE_INST_MAD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_ACT TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_ACT_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_ACT_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_ACT_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_DESC TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_DESC_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_DESC_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_DESC_PREF TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_INST_PREF TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_PARM TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_PARM_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_PROP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_PROP_ALIAS TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_PROP_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_WIRE TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_WIRE_DD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_WIRE_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PORT_WIRE_MD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PROT_RES TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.PROT_RES_DEP TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.ROLE_INST TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.UNIQUE_NAME TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.WF_DATA TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.WF_DEF TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.WF_DEF_LOD TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.WF_TP_MAPPING TO GROUP $base_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE community.WF_TP_MAPPING_DD TO GROUP $base_runtime_group;


CONNECT RESET;
CONNECT TO $WPJCR USER $dba_ID USING $dba_pwd;
GRANT CONNECT ON DATABASE TO GROUP $jcr_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $jcr_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $jcr_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $jcr_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE jcr.ACL TO GROUP $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE jcr.ACL_ENTRY TO GROUP $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE jcr.CONTENT_MAPPING TO GROUP $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE jcr.LNK_USER_ROLE TO GROUP $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE jcr.PROT_RES TO GROUP $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE jcr.PROT_RES_DEP TO GROUP $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE jcr.ROLE_INST TO GROUP $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE jcr.UNIQUE_NAME TO GROUP $jcr_runtime_group;


CONNECT RESET;
CONNECT TO $WPFDBK USER $dba_ID USING $dba_pwd;
GRANT CONNECT ON DATABASE TO GROUP $pzn_runtime_group;
GRANT DBADM ON DATABASE TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $pzn_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.AGGREGATEKEY TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.AGGREGATES TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.AGGREGATESTATUS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.AGGREGATE_CONTENT TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.BROWSERS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.CALENDAR TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.CATEGORIES TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.CATEGORYMAP TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.CATEGORY_PATTERNS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.CATEGORY_SETS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.COOKIESSTATUS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.DOMAIN TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.ENTITIES TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.ENTITYTRAVERSAL TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.HITPARMS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.HIT_FACTS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.HTTPVERSION TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.IMPORTHISTORY TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.JAVASCRIPTSTATUS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.KEY TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.KEY_VALUE_COMBO TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.KEY_VALUE_PAIR TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.LINKAGE TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.LOGCONTROL TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.LOGS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.LOG_FILE_STATUS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.NETWORKS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.PARMS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.PLATFORMS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.PROTOCOLS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.REFERRER TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.REFERRERHOST TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.REFERRERURL TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.RESETSTATUS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.RESOURCES TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.RESULT TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.RETURNCODES TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.SERVERNODES TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.SERVERS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.SESSIONPARMS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.SESSION_FACTS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.SUBDOMAINS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.TIMEOFDAY TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.TIMESPAN TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.USERAGENTS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.USERS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.VALUE TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON feedback.WEB_NODES TO $pzn_runtime_group;


CONNECT RESET;
CONNECT TO $WPLM USER $dba_ID USING $dba_pwd;
GRANT CONNECT ON DATABASE TO GROUP $pzn_runtime_group;
GRANT DBADM ON DATABASE TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN100 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN200 TO GROUP $pzn_runtime_group;
GRANT EXECUTE ON PACKAGE NULLID.SYSSN300 TO GROUP $pzn_runtime_group;
GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO GROUP $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_ADMIN_USERS TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_CFG TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_ITEM_DATA TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_MBA_SCORED TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_RTG_POOL TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_TRX_MENTOR TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_TRX_POOL TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_TRX_TYPE TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_USER_DATA TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_USER_MENTOR TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_USER_RATING TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_USER_TRX TO $pzn_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON likeminds.LPS_VISIT_LIST TO $pzn_runtime_group;


CONNECT RESET;
CONNECT TO $WPJCR USER $dba_ID USING $dba_pwd;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_OBJECTS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_TIMERS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.JOBS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.OBJECTS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.TASKJOBMAPPING TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.TASKS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_USER_SHORTCUT TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_CONTROLLABLES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_LIBRARIES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_PROJECTS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_PROJLIBS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_SYNDICATORS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_SYNDLIBS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_VERSIONS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_VPORTALS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_SYND_FAILURE TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_SYND_SESSION TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.WCM_SYND_EXTRA_DATA TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.OPENJPA_SEQUENCE_TABLE TO $jcr_runtime_group;

 
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTADMINDOMAINS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTACCESSCODES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTCOLLNAME TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTSYSCONTROL TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTATTRDEFS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTATTRGROUP TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTNLSLANGUAGES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTMAXKEYWORD TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTNLSKEYWORDS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTITEMTYPEDEFS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTITVIEWDEFS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTITVIEWID TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTCOMPDEFS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTCOMPATTRS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTCOMPATTRSFK TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTCOMPVIEWDEFS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTCOMPVIEWATTRS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTITEMS001001 TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTITEMVER001001 TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTLINKS001001 TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTMIMETYPES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTITEMSTODELETE TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTXDOOBJECTS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTRI001001 TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTVIEWACCESS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMUT00600001 TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRNODELOCKS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRWS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRNSURIS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRNSPREFIXES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMUTSWIDE0 TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMUTMWIDE0 TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRWSNODES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRLINKS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRDELTALINKS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRLINKREL TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRDELTALR TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRGLBLPROPS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRADDTLPROPS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRNODETYPES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRPROPDEFS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRNODEDEFS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRRNODETYPES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRSUPERTYPES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTIMESTAMPS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRIDS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRDUMMY TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRMAXSNSIDX TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRGENDDL TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRINDEXNAMES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRINDEXES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTSPENDING TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTSERRORS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTSINDEXES TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTSPATHINFO TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTSPOSCOR TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTSNEGCOR TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRAPPL TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRNODEREGISTER TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTSFULLCRAWLTOPICS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTSSUBSCRIPTIONMANAGER TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTSSEEDLISTPENDING TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRTSINCSUBSMSGS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCREDITIONINFO TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCREDITIONS TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRREMOVEHLP TO $jcr_runtime_group;
GRANT SELECT, INSERT, UPDATE, DELETE ON jcr.ICMSTJCRIMPORTREF TO $jcr_runtime_group;


CONNECT RESET;
EOF
db2 -tvf /tmp/GrantDB2RuntimeUserPrivileges.sql
```

**Server: wcm85-1**

#### Configure the JCR domain to support large files

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh datasource-enable-fully-materialize-lob-data
```

### Create a milestone backup

**Server: wcm85-1**

```
/opt/IBM/WebSphere/wp_profile/bin/stopServer.sh WebSphere_Portal -username wpsadmin_local -password passw0rd
```

**Server: wcm85-1**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/01_database_transferred_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
```

### Configure Cluster

**Server: wcm85-1**

#### Start WebSphere_Portal

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh start-portal-server
```

**Server: wcm85-1**

#### Creating and augmenting a Deployment Manager

In contrast to the WebSphere_Portal, and nodeagent servers, its complex to change the dmgr ports afterwards using the console. So please come to a decision first whether you want the dmgr to use the default ports, specifying a starting port, and let PMR use the ports from that starting port, or use a specific set of ports:

##### Using default ports

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management -hostName wcm85-1.example.com -profileName Dmgr01 -profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -cellName wcm85-1Cell01 -nodeName wcm85-1CellManager01 -enableAdminSecurity true -adminUserName wpsadmin_local -adminPassword passw0rd -defaultPorts
```

##### Using a starting port

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management -hostName wcm85-1.example.com -profileName Dmgr01 -profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -cellName wcm85-1Cell01 -nodeName wcm85-1CellManager01 -enableAdminSecurity true -adminUserName wpsadmin_local -adminPassword passw0rd -startingPort 20000
```

##### Using a ports file

```
cat > /tmp/dmgr_ports.props << EOF
CELL_DISCOVERY_ADDRESS=20009
BOOTSTRAP_ADDRESS=20002
IPC_CONNECTOR_ADDRESS=20004
SOAP_CONNECTOR_ADDRESS=20003
ORB_LISTENER_ADDRESS=20008
SAS_SSL_SERVERAUTH_LISTENER_ADDRESS=20005
CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS=20007
CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS=20006
WC_adminhost=20000
WC_adminhost_secure=20001
DCS_UNICAST_ADDRESS=20010
XDAGENT_PORT=20020
OVERLAY_UDP_LISTENER_ADDRESS=20021
OVERLAY_TCP_LISTENER_ADDRESS=20022
DataPowerMgr_inbound_secure=20011
STATUS_LISTENER_ADDRESS=20023
EOF
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management -hostName wcm85-1.example.com -profileName Dmgr01 -profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -cellName wcm85-1Cell01 -nodeName wcm85-1CellManager01 -enableAdminSecurity true -adminUserName wpsadmin_local -adminPassword passw0rd -portsFile /tmp/dmgr_ports.props
```

**Server: wcm85-1**

#### Augmenting the deployment manager

```
cd /opt/IBM/WebSphere/AppServer
unzip -o /opt/IBM/WebSphere/PortalServer/filesForDmgr/filesForDmgr.zip
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -augment -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management.portal.augment -profileName Dmgr01
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
```

**Server: wcm85-1**

#### Post configuration of deployment manager

```
cat > /tmp/post_create_dmgr.py << EOF
print "enabling single sign-on"
result = AdminTask.configureSingleSignon('-enable true -domainName .example.com -interoperable true')
print "setting LTPA token names to LtpaToken, and LtpaToken2"
result = AdminTask.setAdminActiveSecuritySettings('[-customProperties[\"com.ibm.websphere.security.customLTPACookieName=LtpaToken\"]]')
result = AdminTask.setAdminActiveSecuritySettings('[-customProperties[\"com.ibm.websphere.security.customSSOCookieName=LtpaToken2\"]]')
print "allow operation if some of the repositories are down"
result = AdminTask.updateIdMgrRealm('[-name defaultWIMFileBasedRealm -allowOperationIfReposDown true]') 
print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wpsadmin_local -password passw0rd -f /tmp/post_create_dmgr.py
```

**Server: wcm85-1**

#### Importing LTPA key

Ref. <http://www-01.ibm.com/support/docview.wss?uid=swg21320758>

```
cat > /tmp/importLTPAKeys.py << EOF
import java.lang.String as jstr
import java.util.Properties as jprops
import java.io as jio
import javax.management as jmgmt

def printUsage():
    print ""
    print "Usage: install_root/bin/wsadmin -lang jython"
    print "[-user username] [-password password]"
    print "-f /tmp/importLTPAKeys.py LTPAKeyFile key_password"
    print "where install_root is the root directory for WebSphere"
    print "                    Application Server"
    print "      username     is the WebSphere Application Server"
    print "                    user"
    print "      password     is the user password"
    print "      LTPAKeyFile  is the file from which you are"
    print "                    importing the LTPA keys"
    print "      key_password is the password that was used to"
    print "                    encrypt the keys"
    print ""
    print "Sample:"
    print "===================================================================="
    print "wsadmin -lang jython -user tipadmin -password admin123" 
    print " -f \"/tmp/importLTPAKeys.py\" \"/tmp/ltpakeys.txt\" admin123"
    print "===================================================================="
    print ""

# Verify that the correct number of parameters exist
if not (len(sys.argv) == 2):
   sys.stderr.write("Invalid number of arguments\n")
   printUsage()
   sys.exit(101)

password=jstr(sys.argv[1]).getBytes()

security=AdminControl.queryNames( 'process=dmgr,type=SecurityAdmin,*' )

securityON=jmgmt.ObjectName(security)

fin=jio.FileInputStream(sys.argv[0])
ltpaKeys=jprops()
ltpaKeys.load(fin)
fin.close()

params=[ltpaKeys, password]
signature=['java.util.Properties', '[B']

AdminControl.invoke_jmx(securityON,'importLTPAKeys', params, signature)
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wpsadmin_local -password passw0rd -f /tmp/importLTPAKeys.py /net/main/srv/common-setup/ltpa/example-ltpa.key passw0rd
```

**Server: wcm85-1**

#### Importing custom CA(s)

*NB: The following commands expect the SSL certificates to be PEM (ASCII) formatted, and with the .cer extension. And don't use spaces in the filenames.*

Check the certificates directory

```
ls -1 /net/main/srv/common-setup/ssl/ca-certs/
example-ca.cer
```

Create script to import certificates

```
cat > /tmp/import-ca-cert.py << EOF
import re 

def printUsage():
    print ""
    print "Usage: install_root/bin/wsadmin -lang jython"
    print "[-user username] [-password password]"
    print "-f /tmp/import-ca-certs.py CaFile label"
    print "where install_root is the root directory for WebSphere"
    print "                    Application Server"
    print "      username     is the WebSphere Application Server"
    print "                    user"
    print "      password     is the user password"
    print "      CaFile       is the file from which you are"
    print "                    importing the cell truststore"
    print "      label        is the label of the the certificate"
    print "                    in the keystore"
    print ""
    print "Sample:"
    print "===================================================================="
    print "wsadmin -lang jython -user tipadmin -password admin123" 
    print " -f \"/tmp/import-ca-certs.py\" \"/tmp/example-root-ca.cer\" example-root-ca"
    print "===================================================================="
    print ""


# Verify that the correct number of parameters exist
if not (len(sys.argv) == 2):
   sys.stderr.write("Invalid number of arguments\n")
   printUsage()
   sys.exit(101)

ca_path = sys.argv[0] 
ca_alias = sys.argv[1] 

cell = AdminControl.getCell() 

certificates = AdminTask.listSignerCertificates('[-keyStoreName CellDefaultTrustStore -keyStoreScope (cell):' + cell + ' ]').splitlines() 
for certificate in certificates: 
 certificate = re.sub('^\[\[','[',certificate) 
 certificate = re.sub('\]\]$',']',certificate) 
 details = re.findall(r'\[([^]]*)\]',certificate) 
 for detail in details: 
   if ( detail == 'alias ' + ca_alias + '' ): 
     print 'old ca certificate ' + ca_alias + ' found - deleting' 
     result = AdminTask.deleteSignerCertificate('[-keyStoreName CellDefaultTrustStore -keyStoreScope (cell):' + cell + ' -certificateAlias ' + ca_alias + ' ]') 

print 'Adding custom CA to cell default trust store' 
result = AdminTask.addSignerCertificate('[-keyStoreName CellDefaultTrustStore -keyStoreScope (cell):' + cell + ' -certificateFilePath ' + ca_path + ' -base64Encoded true -certificateAlias ' + ca_alias + ' ]') 
print '+++ saving configuration +++'
result = AdminConfig.save() 
EOF
```

Import certificates in directory

```
for CERTFILE in `ls -1 /net/main/srv/common-setup/ssl/ca-certs/*`; do
  CERTLABEL=`basename $CERTFILE | sed 's|\.cer$||'`
  /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wpsadmin_local -password passw0rd -f /tmp/import-ca-cert.py ${CERTFILE} ${CERTLABEL}
done
```

**Server: wcm85-1**

#### Restart deployment manager

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wpsadmin_local -password passw0rd
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
```

**Server: wcm85-1**

#### Create Cluster

Federate node

```
echo "PrimaryNode=true" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
echo "WasRemoteHostName=wcm85-1.example.com" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

NB: If you’re not using the standard ports, then you need to change to the SOAP port that the deployment manager is listening.

```
echo "WasSoapPort=8879" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties

/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" -DDmgrNodeName=wcm85-1CellManager01 -DDmgrCellName=wcm85-1Cell01 -DdmgrProfilePath=/opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -DisRemoteDmgr=true add-node
```

If you don't want to use the default ports for the node agent, then run the` addNode.sh` command directly with `-startingport <portnumber>`, or `-portprops <qualified-filename>` similar to when you created the deployment manager. Fx:

```
/opt/IBM/WebSphere/wp_profile/bin/addNode.sh wcm85-1.example.com -includeapps -includebuses -username wpsadmin_local -password passw0rd -startingport 30000
```

Post federation

```
echo "ClusterName=PortalCluster" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties

/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" cluster-node-config-post-federation
```

Setup cluster

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh cluster-node-config-cluster-setup
```

**Server: wcm85-1**

#### Stop servers

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wpsadmin_local -password passw0rd -stopservers && \
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wpsadmin_local -password passw0rd
```

### Create a milestone backup

**Server: wcm85-1**

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wpsadmin_local -password passw0rd -stopservers
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wpsadmin_local -password passw0rd
```

**Server: wcm85-1**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/02_cluster_created_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
```

### Enable federated security (LDAP)

**Server: wcm85-1**

#### Prepare wkplc properties files

`cp /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc.properties` `/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc.properties.pre-ldap`

```
cat >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties << EOF
federated.ldap.id=RepositoryID_ldap.example.com:636
federated.ldap.host=ldap.example.com
federated.ldap.port=636
federated.ldap.bindDN=uid=wpsbind,ou=users,o=example
federated.ldap.bindPassword=passw0rd
federated.ldap.ldapServerType=IDS6
federated.ldap.baseDN=o=example
federated.ldap.et.group.objectClasses=groupOfNames
federated.ldap.et.personaccount.objectClasses=inetOrgPerson
federated.ldap.gm.groupMemberName=member 
federated.ldap.gm.objectClass=groupOfNames
federated.ldap.gm.scope=nested
federated.ldap.gm.dummyMember=uid=dummy,ou=users,o=example
federated.ldap.et.group.searchFilter=(objectclass=groupOfNames)
federated.ldap.et.group.searchBases=
federated.ldap.et.group.objectClassesForCreate=groupOfNames
federated.ldap.et.personaccount.searchFilter=(objectclass=inetOrgPerson)
federated.ldap.et.personaccount.searchBases=
federated.ldap.et.personaccount.objectClassesForCreate=inetOrgPerson
federated.ldap.gc.updateGroupMembership=false
federated.ldap.gc.name=ibm-allGroups
federated.ldap.gc.scope=all
federated.ldap.loginProperties=uid
federated.ldap.sslEnabled=true
federated.ldap.sslConfiguration=CellDefaultSSLSettings
EOF
```

**Server: wcm85-1**

#### Start deployment manager, and nodeagent

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
/opt/IBM/WebSphere/wp_profile/bin/startNode.sh
```

**Server: wcm85-1**

#### Adding LDAP server to WAS cell’s federated repository (VMM)

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" validate-federated-ldap && \
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" wp-create-ldap recycle-dmgr-if-cluster
```

**Server: wcm85-1**

#### Enable connection pool, and LDAP server timeout

```
cat > /tmp/configureVmmLDAP.py << EOF
ldapHostName = 'ldap.example.com'
ldapPort = '636'
ldapTimeout = '30'
ldapConnectionPool = 'true'
vmmRealmID = ldapHostName + ':' + ldapPort
vmmRepositoryID = 'RepositoryID_' + ldapHostName + ':' + ldapPort

print 'setting LDAP connection timeout on ' + vmmRepositoryID
result = AdminTask.updateIdMgrLDAPServer('[-id ' + vmmRepositoryID + ' -host ' + ldapHostName + ' -connectTimeout ' + ldapTimeout + ']')

print 'enabling LDAP connection pool ' + vmmRepositoryID
result = AdminTask.updateIdMgrLDAPServer('[-id ' + vmmRepositoryID + ' -host ' + ldapHostName + ' -connectionPool ' + ldapConnectionPool + ']')

print '***** saving configuration *****'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wpsadmin_local -password passw0rd -f /tmp/configureVmmLDAP.py
```

**Server: wcm85-1**

#### Set LDAP entity types

```
cat >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties << EOF
groupParent=ou=groups,o=example
groupRdnProperties=cn
personAccountParent=ou=users,o=example
personAccountRdnProperties=uid
EOF

/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" wp-set-entitytypes
```

Restart cell

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wpsadmin_local -password passw0rd -stopservers && \
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wpsadmin_local -password passw0rd && \
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh && \
/opt/IBM/WebSphere/wp_profile/bin/startNode.sh
```

**Server: wcm85-1**

#### Reregister scheduled tasks administrator

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" stop-portal-server start-portal-server reregister-scheduler-tasks
```

**Server: wcm85-1**

#### Changing WAS administrator to a user from LDAP

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh wp-change-was-admin-user -DWasUserid=wpsadmin_local -DWasPassword=passw0rd -DnewAdminId=uid=wasadmin,ou=users,o=example -DnewAdminPw=passw0rd
```

Restart servers

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" recycle-servers-after-security-change
```

Update WAS administrator credentials in wkplc parent

```
sed -i 's/^WasUserid=.*/WasUserid=uid=wasadmin,ou=users,o=example/g' /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
sed -i 's/^WasPassword=.*/WasPassword=passw0rd/g' /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

Update wkplc.properties

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh  -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
```

**Server: wcm85-1**

#### Changing Web Content Manager administrator to a user from LDAP

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh wp-change-portal-admin-user -DnewAdminId=uid=wpsadmin,ou=users,o=example -DnewAdminPw=passw0rd -DnewAdminGroupId=cn=wpsadmins,ou=groups,o=example
```

Restart servers

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" recycle-servers-after-security-change
```

Update WP administrator credentials in wkplc parent

```
sed -i 's/^PortalAdminId=.*/PortalAdminId=uid=wpsadmin,ou=users,o=example/g' /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
sed -i 's/^PortalAdminPwd=.*/PortalAdminPwd=passw0rd/g' /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

Update wkplc.properties

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh  -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
```

**Server: wcm85-1**

#### Changing VMM realm name

The realm name *\<ldap host name\>:\<ldap listening port\>* is chosen to ensure backward compatibility with LTPA v1 services such as Domino HTTP servers.

```
echo "federated.primaryAdminId=uid=wasadmin,ou=users,o=example" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
echo "federated.realm=ldap.example.com:636" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
echo "federated.serverId=uid=wasadmin,ou=users,o=example" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
echo "federated.serverPassword=passw0rd" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties

/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" wp-modify-federated-security
```

Restart servers

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" recycle-servers-after-security-change
```

**Server: wcm85-1**

#### Update search administrator

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" start-portal-server action-fixup-after-security-change-portal-wp.search.webscanner
```

Restart all servers

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" recycle-servers-after-security-change start-portal-server
```

**Server: wcm85-1**

#### Validate federated LDAP attributes

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh wp-validate-federated-ldap-attribute-config
```

**Server: wcm85-1**

#### Run the member fixer tool

```
echo "uid=wpsadmin_local,o=defaultWIMFileBasedRealm -> uid=wpsadmin,ou=users,o=example" >> /opt/IBM/WebSphere/wp_profile/PortalServer/wcm/shared/app/config/wcmservices/MemberFixerModule.properties

/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" -DallLibraries=true -Dfix=true -DaltDn=update -DmismatchedId=update -DinvalidDn=update -DnoRealmDn=true run-wcm-admin-task-member-fixer
```

Restart Web Content Manager

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" stop-portal-server start-portal-server
```

**Server: wcm85-1**

#### Mapping LDAP attributes to WAS VMM attributes

Add attribute mapping to wkplc

```
echo "federated.ldap.attributes.mapping.ldapName=uid,cn,sn,preferredLanguage,displayName,initials,mail,mail,jpegPhoto,labeledURI,carLicense,telephoneNumber,facsimileTelephoneNumber,pager,mobile,homePostalAddress,postalAddress,roomNumber,l,l,st,st,street,postalCode,city,employeeType,employeeNumber,manager,secretary,departmentNumber,title,title,c,c,givenName,homePostalAddress,postalAddress,description,businessCategory,seeAlso,ibm-kn" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
echo "federated.ldap.attributes.mapping.portalName=uid,cn,sn,preferredLanguage,displayName,initials,mail,ibm-primaryEmail,jpegPhoto,labeledURI,carLicense,telephoneNumber,facsimileTelephoneNumber,pager,mobile,homePostalAddress,postalAddress,roomNumber,l,localityName,st,stateOrProvinceName,street,postalCode,city,employeeType,employeeNumber,manager,secretary,departmentNumber,title,ibm-jobTitle,c,countryName,givenName,homeAddress,businessAddress,description,businessCategory,seeAlso,kerberosId" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

Creating the mapping

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" wp-validate-federated-ldap-attribute-config
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" wp-update-federated-ldap-attribute-config
```

Restart all servers

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" recycle-servers-after-security-change start-portal-server
```

Produce, and check the attribute mapping table

```
(cd /opt/IBM/WebSphere/wp_profile/ConfigEngine;/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh wp-query-attribute-config) && \
w3m /opt/IBM/WebSphere/wp_profile/ConfigEngine/log/availableAttributes.html
```

**Server: wcm85-1**

#### Map wasadmins LDAP group to all administrator roles in ISC

```
cat > /tmp/map-wasadmins-to-all-roles.py << EOF
realmName = "ldap.example.com:636"
groupID = "wasadmins"
groupDN = "cn=wasadmins,ou=groups,o=example"

print 'Removing ' + groupID + ' from any existing mappings'
groups = AdminConfig.list('GroupExt')
if len(groups) > 0:
  groups = groups.splitlines()
  for group in groups:
    groupName = AdminConfig.showAttribute(group, 'name')
    if groupName == groupID + '@' + realmName:
      print 'removing ' + groupName
      result = AdminConfig.remove(group)

print 'Mapping group ' + groupID + ' to admin console roles'
result = AdminTask.mapGroupsToAdminRole('[-roleName adminsecuritymanager -accessids [group:' + realmName + '/' + groupDN + '] -groupids [' + groupID + '@' + realmName + ']]')
result = AdminTask.mapGroupsToAdminRole('[-roleName administrator        -accessids [group:' + realmName + '/' + groupDN + '] -groupids [' + groupID + '@' + realmName + ']]')
result = AdminTask.mapGroupsToAuditRole('[-roleName auditor              -accessids [group:' + realmName + '/' + groupDN + '] -groupids [' + groupID + '@' + realmName + ']]')
result = AdminTask.mapGroupsToAdminRole('[-roleName iscadmins            -accessids [group:' + realmName + '/' + groupDN + '] -groupids [' + groupID + '@' + realmName + ']]')
result = AdminTask.mapGroupsToAdminRole('[-roleName configurator         -accessids [group:' + realmName + '/' + groupDN + '] -groupids [' + groupID + '@' + realmName + ']]')
result = AdminTask.mapGroupsToAdminRole('[-roleName deployer             -accessids [group:' + realmName + '/' + groupDN + '] -groupids [' + groupID + '@' + realmName + ']]')
result = AdminTask.mapGroupsToAdminRole('[-roleName monitor              -accessids [group:' + realmName + '/' + groupDN + '] -groupids [' + groupID + '@' + realmName + ']]')
result = AdminTask.mapGroupsToAdminRole('[-roleName operator             -accessids [group:' + realmName + '/' + groupDN + '] -groupids [' + groupID + '@' + realmName + ']]')

print '+++ saving configuration +++'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
result = AdminControl.invoke(dmgr, 'multiSync', '[false]')

print 'refreshing roles'
authGrpMgrDmgr = AdminControl.completeObjectName('WebSphere:type=AuthorizationGroupManager,process=dmgr,*')
result = AdminControl.invoke(authGrpMgrDmgr, 'refreshAll') 
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/map-wasadmins-to-all-roles.py
```

**Server: wcm85-1**

#### Map LDAP user to all ISC roles

```
cat > /tmp/map-iscadmin-to-all-roles.py << EOF
realmName = "ldap.example.com:636"
userID = "iscadmin"
userDN = "uid=iscadmin,ou=users,o=example"

print 'Removing ' + userID + ' from all existing role mappings'
userExts = AdminConfig.list('UserExt')
if len(userExts) > 0:
  userExts = userExts.splitlines()
  for userExt in userExts:
    userExtName = AdminConfig.showAttribute(userExt, 'name')
    if userExtName == userID:
      print 'removing ' + userExtName
      result = AdminConfig.remove(userExt)

print 'Mapping user ' + userID + ' to admin console roles'
result = AdminTask.mapUsersToAdminRole('[-roleName adminsecuritymanager -accessids [user:' + realmName + '/' + userDN + '] -userids [' + userID + ']]')
result = AdminTask.mapUsersToAdminRole('[-roleName administrator        -accessids [user:' + realmName + '/' + userDN + '] -userids [' + userID + ']]')
result = AdminTask.mapUsersToAuditRole('[-roleName auditor              -accessids [user:' + realmName + '/' + userDN + '] -userids [' + userID + ']]')
result = AdminTask.mapUsersToAdminRole('[-roleName iscadmins            -accessids [user:' + realmName + '/' + userDN + '] -userids [' + userID + ']]')
result = AdminTask.mapUsersToAdminRole('[-roleName configurator         -accessids [user:' + realmName + '/' + userDN + '] -userids [' + userID + ']]')
result = AdminTask.mapUsersToAdminRole('[-roleName deployer             -accessids [user:' + realmName + '/' + userDN + '] -userids [' + userID + ']]')
result = AdminTask.mapUsersToAdminRole('[-roleName monitor              -accessids [user:' + realmName + '/' + userDN + '] -userids [' + userID + ']]')
result = AdminTask.mapUsersToAdminRole('[-roleName operator             -accessids [user:' + realmName + '/' + userDN + '] -userids [' + userID + ']]')

print '+++ saving configuration +++'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
result = AdminControl.invoke(dmgr, 'multiSync', '[false]')

print 'refreshing roles'
authGrpMgrDmgr = AdminControl.completeObjectName('WebSphere:type=AuthorizationGroupManager,process=dmgr,*')
result = AdminControl.invoke(authGrpMgrDmgr, 'refreshAll') 
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/map-iscadmin-to-all-roles.py
```

### Create a milestone backup

**Server: wcm85-1**

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
```

**Server: wcm85-1**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/03_ldap_configured_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
```

## Base installation, and configuration of additional Web Content Manager node

### Installing Web Content Manager 8.5.0.0

**Server: wcm85-2**

#### Install WebSphere Portal Server

```
PORTAL_PASSWORD=$(imcl encryptString passw0rd)

imcl install com.ibm.websphere.PORTAL.SERVER.v85,ce.install,portal.binary\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -eclipseLocation /opt/IBM/WebSphere/PortalServer\
 -installFixes none\
 -log /tmp/install-wcm8500-log.xml\
 -nl en\
 -record /tmp/install-wcm8500-response.xml\
 -repositories /net/files/srv/install/wp/8500/WP85_Server\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -properties \
user.configengine.binaryLocation,,com.ibm.websphere.PORTAL.SERVER.v85=/opt/IBM/WebSphere/ConfigEngine,\
user.was.installLocation,,com.ibm.websphere.PORTAL.SERVER.v85=/opt/IBM/WebSphere/AppServer,\
user.wp.wasprofiles.location,,com.ibm.websphere.PORTAL.SERVER.v85=/opt/IBM/WebSphere/AppServer/profiles,\
user.cw.userid,,com.ibm.websphere.PORTAL.SERVER.v85=wpsadmin_local,\
user.cw.password,,com.ibm.websphere.PORTAL.SERVER.v85=${PORTAL_PASSWORD},\
user.iim.currentlocale,,com.ibm.websphere.PORTAL.SERVER.v85=en,\
user.wp.base.offering,,com.ibm.websphere.PORTAL.SERVER.v85=portal.server\
 -showVerboseProgress
```

**Server: wcm85-2**

#### Install Web Content Manager license

```
imcl install com.ibm.websphere.PORTAL.WCM.v85,enable.upsell\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -eclipseLocation /opt/IBM/WebSphere/PortalServer\
 -installFixes none\
 -log /tmp/install-wcm8500-log.xml\
 -nl en\
 -record /tmp/install-wcm8500-response.xml\
 -repositories /net/files/srv/install/wcm/8500/WP85_WCM\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgres
```

### Installing WebSphere Web Content Manager 8.5.0.0 CF04

**Server: wcm85-2**

Kill the configuration wizard server:

```
/opt/IBM/WebSphere/AppServer/profiles/cw_profile/bin/stopServer.sh server1  -username wpsadmin_local -password passw0rd
```

Installing CF

```
imcl install com.ibm.websphere.PORTAL.SERVER.v85\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -log /tmp/install-wp8500cf04-log.xml\
 -nl en\
 -record /tmp/install-wp8500cf04-response.xml\
 -repositories /net/files/srv/install/wpcfs/8500cf04/server\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

**Server: wcm85-2**

Ensure that additional Web Content Manager nodes have their WP profiles updated automatically

```
cat >> /opt/IBM/WebSphere/PortalServer/wps.properties << EOT
ProfileName=wp_profile
ProfileDirectory=/opt/IBM/WebSphere/wp_profile
EOT
```

### Create additional Web Content Manager node profile

**Server: wcm85-2**

#### Copy profileTemplate from wcm85-1

```
mkdir /opt/IBM/WebSphere/PortalServer/profileTemplates
scp wcm85-1:/opt/IBM/WebSphere/PortalServer/profileTemplates/profileTemplates.zip /opt/IBM/WebSphere/PortalServer/profileTemplates/
```

**Server: wcm85-2**

#### Install Web Content Manager profile template

```
(cd /opt/IBM/WebSphere/PortalServer/profileTemplates && \
unzip -o profileTemplates.zip && \
chmod -R 755 /opt/IBM/WebSphere/PortalServer/profileTemplates && \
./installPortalTemplates.sh /opt/IBM/WebSphere/AppServer)
```

**Server: wcm85-2**

#### Create wp_profile

##### Using default ports

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/PortalServer/profileTemplates/managed.portal -profileName wp_profile -profilePath /opt/IBM/WebSphere/wp_profile -cellName wcm85-2Node01 -nodeName wcm85-2Node01 -hostName wcm85-2.example.com -defaultPorts
```

##### Using a starting port

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/PortalServer/profileTemplates/managed.portal -profileName wp_profile -profilePath /opt/IBM/WebSphere/wp_profile -cellName wcm85-2Node01 -nodeName wcm85-2Node01 -hostName wcm85-2.example.com -startingPort 20000
```

##### Using a ports file

```
cat > /tmp/dmgr_ports.props << EOF
CELL_DISCOVERY_ADDRESS=20009
BOOTSTRAP_ADDRESS=20002
IPC_CONNECTOR_ADDRESS=20004
SOAP_CONNECTOR_ADDRESS=20003
ORB_LISTENER_ADDRESS=20008
SAS_SSL_SERVERAUTH_LISTENER_ADDRESS=20005
CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS=20007
CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS=20006
WC_adminhost=20000
WC_adminhost_secure=20001
DCS_UNICAST_ADDRESS=20010
XDAGENT_PORT=20020
OVERLAY_UDP_LISTENER_ADDRESS=20021
OVERLAY_TCP_LISTENER_ADDRESS=20022
DataPowerMgr_inbound_secure=20011
STATUS_LISTENER_ADDRESS=20023
EOF
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/PortalServer/profileTemplates/managed.portal -profileName wp_profile -profilePath /opt/IBM/WebSphere/wp_profile -cellName wcm85-2Node01 -nodeName wcm85-2Node01 -hostName wcm85-2.example.com -portsFile /tmp/dmgr_ports.props
```

**Server: wcm85-2**

#### Check node can connect to database

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh validate-database
```

**Server: wcm85-2**

#### Federate node

```
cat > /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties << EOF
PrimaryNode=false
WasRemoteHostName=wcm85-1.example.com
WasSoapPort=8879
WasUserid=uid=wasadmin,ou=users,o=example
WasPassword=passw0rd
PortalAdminId=uid=wpsadmin,ou=users,o=example
PortalAdminPwd=passw0rd
EOF

/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" -DisRemoteDmgr=true add-node
```

If you don't want to use the default ports for the node agent, then run the addNode.sh command directly with -startingport \<portnumber\>, or -portprops \<qualified-filename\> similar to when you created the deployment manager. Fx:

```
/opt/IBM/WebSphere/wp_profile/bin/addNode.sh wcm85-1.example.com -includeapps -includebuses -username wasadmin -password passw0rd -startingport 30000
```

**Server: wcm85-2**

#### Add WebSphere_Portal to PortalCluster

```
echo "ClusterName=PortalCluster" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties

/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"  cluster-node-config-cluster-setup-additional
```

Start WebSphere_Portal server

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh start-portal-server
```

### Create a milestone backup

**Server: wcm85-1, wcm85-2**

Stop node agent and servers:

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
```

**Server: wcm85-1**

Stop deployment manager:

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
```

**Server: wcm85-1, wcm85-2**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/05_additional_portal_federated_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
```

## Using custom ports

### Setting ports during installation

**Server: wcm85-1 wcm85-2**

Of course you can also define which ports you want to use while installing Web Content Manager, and federating profile:

When installing Web Content Manager you can only define an alternative starting port, but not specific ports. To change the starting ports for WebSphere_Portal change this line in the -properties,

```
user.wp.portal.port,,com.ibm.websphere.PORTAL.SERVER.v85=30000
```

When federating the profile you can either set a starting port, or set specific ports using addnode with either

```
/opt/IBM/WebSphere/wp_profile/bin/addNode.sh wcm85-1.example.com -includeapps -includebuses -username wpsadmin_local -password passw0rd -startingport 30000
```

Or use

```
cat > /tmp/nodeagent_ports.props << EOF
BOOTSTRAP_ADDRESS=30000
ORB_LISTENER_ADDRESS=30006
CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS=30005
CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS=30004
DCS_UNICAST_ADDRESS=30010
NODE_DISCOVERY_ADDRESS=30007
NODE_IPV6_MULTICAST_DISCOVERY_ADDRESS=30009
NODE_MULTICAST_DISCOVERY_ADDRESS=30008
SAS_SSL_SERVERAUTH_LISTENER_ADDRESS=30003
SOAP_CONNECTOR_ADDRESS=30001
IPC_CONNECTOR_ADDRESS=30002
XDAGENT_PORT=30011
OVERLAY_TCP_LISTENER_ADDRESS=30013
OVERLAY_UDP_LISTENER_ADDRESS=30012
EOF
/opt/IBM/WebSphere/wp_profile/bin/addNode.sh wcm85-1.example.com -includeapps -includebuses -username wasadmin -password passw0rd -portprops /tmp/nodeagent_ports.props
```

### Changing ports after installation:

**Server: wcm85-1 wcm85-2**

You can always change ports on the nodeagent, and WebSphere_Portal server afterwards with ConfigEngine.

Changing ports using a starting port for nodeagent

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh modify-ports-by-startport -DModifyPortsServer=nodeagent -DStartPort=30100
```

Changing ports using a ports file for nodeagent

```
cat > /tmp/nodeagent_ports.props << EOF
BOOTSTRAP_ADDRESS=30106
ORB_LISTENER_ADDRESS=30111
CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS=30112
CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS=30101
DCS_UNICAST_ADDRESS=30104
NODE_DISCOVERY_ADDRESS=30105
NODE_IPV6_MULTICAST_DISCOVERY_ADDRESS=30107
NODE_MULTICAST_DISCOVERY_ADDRESS=30110
SAS_SSL_SERVERAUTH_LISTENER_ADDRESS=30108
SOAP_CONNECTOR_ADDRESS=30109
IPC_CONNECTOR_ADDRESS=30100
XDAGENT_PORT=30102
OVERLAY_TCP_LISTENER_ADDRESS=30113
OVERLAY_UDP_LISTENER_ADDRESS=30103
EOF
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh modify-ports-by-portsfile -DModifyPortsServer=nodeagent -DPortsFile=/tmp/nodeagent_ports.props
```

Changing ports using a starting port for WebSphere_Portal.

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh modify-ports-by-startport -DModifyPortsServer=WebSphere_Portal -DStartPort=10032
```

Changing ports using a ports file for WebSphere_Portal

```
cat > /tmp/WebSphere_Portal_ports.props << EOF
BOOTSTRAP_ADDRESS=10032
SOAP_CONNECTOR_ADDRESS=10033
ORB_LISTENER_ADDRESS=10034
SAS_SSL_SERVERAUTH_LISTENER_ADDRESS=10035
CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS=10036
CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS=10037
WC_adminhost=10038
WC_defaulthost=10039
DCS_UNICAST_ADDRESS=10040
WC_adminhost_secure=10041
WC_defaulthost_secure=10042
SIP_DEFAULTHOST=10043
SIP_DEFAULTHOST_SECURE=10044
OVERLAY_UDP_LISTENER_ADDRESS=10045
OVERLAY_TCP_LISTENER_ADDRESS=10046
IPC_CONNECTOR_ADDRESS=10047
SIB_ENDPOINT_ADDRESS=10048
SIB_ENDPOINT_SECURE_ADDRESS=10049
SIB_MQ_ENDPOINT_ADDRESS=10050
SIB_MQ_ENDPOINT_SECURE_ADDRESS=10051
EOF
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh modify-ports-by-portsfile -DModifyPortsServer=WebSphere_Portal -DPortsFile=/tmp/WebSphere_Portal_ports.props
```

### Changing the dmgr server ports

**Server: wcm85-1**

This is a bit dodgy, and can break your DMGR, but it's supposed to work.

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
cat > /tmp/change_ports_dmgr.py << EOF
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName CELL_DISCOVERY_ADDRESS -host wcm85-1.example.com -port 20009 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName BOOTSTRAP_ADDRESS -host wcm85-1.example.com -port 20002 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName IPC_CONNECTOR_ADDRESS -host wcm85-1.example.com -port 20004 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName SOAP_CONNECTOR_ADDRESS -host wcm85-1.example.com -port 20003 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName ORB_LISTENER_ADDRESS -host wcm85-1.example.com -port 20008 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName SAS_SSL_SERVERAUTH_LISTENER_ADDRESS -host wcm85-1.example.com -port 20005 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS -host wcm85-1.example.com -port 20007 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS -host wcm85-1.example.com -port 20006 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName WC_adminhost -host wcm85-1.example.com -port 20000 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName WC_adminhost_secure -host wcm85-1.example.com -port 20001 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName DCS_UNICAST_ADDRESS -host wcm85-1.example.com -port 20010 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName XDAGENT_PORT -host wcm85-1.example.com -port 20020 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName OVERLAY_UDP_LISTENER_ADDRESS -host wcm85-1.example.com -port 20021 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName OVERLAY_TCP_LISTENER_ADDRESS -host wcm85-1.example.com -port 20022 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName DataPowerMgr_inbound_secure -host wcm85-1.example.com -port 20011 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wcm85-1CellManager01 -endPointName STATUS_LISTENER_ADDRESS -host wcm85-1.example.com -port 20023 -modifyShared true]')
print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype NONE -lang jython -username wasadmin -password passw0rd -f /tmp/change_ports_dmgr.py
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh

vi /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc.properties
```

Set:

```
WasSoapPort=20003
```

## IHS installation

### Installing IBM HTTP Server, IBM WebSphere Plugin, and WebSphere Customization Toolbox 8.5.5.2

**Server: wcm85-1 wcm85-2**

#### Installing IBM HTTP Server

```
imcl install com.ibm.websphere.IHS.v85 \
 -acceptLicense\
 -eclipseLocation /opt/IBM/HTTPServer\
 -installationDirectory /opt/IBM/HTTPServer\
 -installFixes none\
 -log /tmp/install-ihs8552-log.xml\
 -nl en\
 -record /tmp/install-ihs8552-response.xml\
 -repositories /net/files/srv/install/wassup/8550,\
/net/files/srv/install/wasfps/8552/wassup\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -properties \
user.ihs.http.server.service.name=none,\
user.ihs.httpPort=80,\
user.ihs.installHttpService=false\
 -showVerboseProgress
```

**Server: wcm85-1 wcm85-2**

#### Installing IBM WebSphere Plugin

```
imcl install com.ibm.websphere.PLG.v85 \
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/Plugins\
 -installationDirectory /opt/IBM/WebSphere/Plugins\
 -installFixes none\
 -log /tmp/install-plg8552-log.xml\
 -nl en\
 -record /tmp/install-plg8552-response.xml\
 -repositories /net/files/srv/install/wassup/8550,\
/net/files/srv/install/wasfps/8552/wassup\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

**Server: wcm85-1 wcm85-2**

#### Installing IBM WebSphere Toolbox

```
imcl install com.ibm.websphere.WCT.v85 \
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/Toolbox\
 -installationDirectory /opt/IBM/WebSphere/Toolbox\
 -installFixes none\
 -log /tmp/install-wct8552-log.xml\
 -nl en\
 -record /tmp/install-wct8552-response.xml\
 -repositories /net/files/srv/install/wassup/8550,\
/net/files/srv/install/wasfps/8552/wct\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

**Server: wcm85-1 wcm85-2**

#### IBM HTTP Server, and IBM HTTP Administration Server configuration

```
if [ "$(uname -m)"=="x86_64" ]; then ARCH=64; else ARCH=32; fi
cat > /tmp/configure_ihs_responsefile.txt << EOF
configType=remote
enableAdminServerSupport=true
enableUserAndPass=true
enableWinService=false
ihsAdminCreateUserAndGroup=true
ihsAdminPassword=passw0rd
ihsAdminPort=8008
ihsAdminUnixUserGroup=ihs
ihsAdminUnixUserID=ihs
ihsAdminUserGroup="ihsadmins"
ihsAdminUserID=ihsadmin
mapWebServerToApplications=true
wasMachineHostname=wcm85-1.example.com
webServerConfigFile1=/opt/IBM/HTTPServer/conf/httpd.conf
webServerDefinition="webserver1"
webServerHostName=$HOSTNAME.example.com
webServerInstallArch="${ARCH}"
webServerPortNumber="80"
webServerSelected=ihs
webServerType="IHS"
EOF

/opt/IBM/WebSphere/Toolbox/WCT/wctcmd.sh -tool pct -defLocPathname /opt/IBM/WebSphere/Plugins -defLocName /opt/IBM/WebSphere/Plugins/config/webserver1 -createDefinition -response /tmp/configure_ihs_responsefile.txt
```

### Adding additional IHS configuration

**Server: wcm85-1 wcm85-2**

#### Add typical configuration to IHS

```
cat > /opt/IBM/HTTPServer/conf/httpd.conf.include << EOF
LoadModule deflate_module modules/mod_deflate.so
LoadModule expires_module modules/mod_expires.so
LoadModule headers_module modules/mod_headers.so
LoadModule ibm_ssl_module modules/mod_ibm_ssl.so
LoadModule rewrite_module modules/mod_rewrite.so

# worker MPM
#
# For tuning recommendations, refer to <NEWINFOCENTERURL>.
#
# ThreadLimit: maximum setting of ThreadsPerChild
# ServerLimit: maximum setting of StartServers
# StartServers: initial number of server processes to start
# MaxClients: maximum number of simultaneous client connections
# MinSpareThreads: minimum number of worker threads which are kept spare
# MaxSpareThreads: maximum number of worker threads which are kept spare
# ThreadsPerChild: constant number of worker threads in each server process
# MaxRequestsPerChild: maximum number of requests a server process serves
<IfModule worker.c>
  ThreadLimit        100
  ServerLimit       1000
  StartServers        50
  MaxClients       10000
  MinSpareThreads     25
  MaxSpareThreads     75
  ThreadsPerChild     25
  MaxRequestsPerChild  0
</IfModule>

#
# ServerAdmin: Your address, where problems with the server should be
# e-mailed.  This address appears on some server-generated pages, such
# as error documents.  e.g. admin@your-domain.com
#
ServerAdmin webmaster@example.com

#
# ServerTokens
# This directive configures what you return as the Server HTTP response
# Header. The built-in default is 'Full' which sends information about
# the OS-type and compiled in modules.  The recommended value is 'Prod'
# which sends the least information.
# Set to one of:  Full | OS | Minor | Minimal | Major | Prod
# where Full conveys the most information, and Prod the least.
#
ServerTokens Prod

#
# Optionally add a line containing the server version and virtual host
# name to server-generated pages (internal error documents, FTP directory
# listings, mod_status and mod_info output etc., but not CGI generated
# documents or custom error documents).
# Set to "EMail" to also include a mailto: link to the ServerAdmin.
# Set to one of:  On | Off | EMail
#
ServerSignature Off

#
# The AllowEncodedSlashes directive allows URLs which contain encoded
# path separators (%2F for / and additionally %5C for \ on according
# systems) to be used. Normally such URLs are refused with a 404 (Not
# found) error.
AllowEncodedSlashes On

#
# Action lets you define media types that will execute a script whenever
# a matching file is called. This eliminates the need for repeated URL
# pathnames for oft-used CGI file processors.
# Format: Action media/type /cgi-script/location
# Format: Action handler-name /cgi-script/location
#

#
# Customizable error responses come in three flavors:
# 1) plain text 2) local redirects 3) external redirects
#
# Some examples:
#ErrorDocument 500 "The server made a boo boo."
#ErrorDocument 404 /missing.html
#ErrorDocument 404 "/cgi-bin/missing_handler.pl"
#ErrorDocument 402 http://www.example.com/subscription_info.html
#
ErrorDocument 500 /500.html

#
# IBM standard configurations and optimizations - picked up from various IBM
# documentations.
#

# SSL Configuration
<IfModule mod_ibm_ssl.c>
  Listen 0.0.0.0:443
  <VirtualHost *:443>
    ServerName $HOSTNAME.example.com
    #DocumentRoot htdocs
    
    # Enable SSL for this VirtualHost - duh!
    SSLEnable

    # And disable vulnerable SSL protocols
    SSLProtocolDisable SSLv2 SSLv3
  </VirtualHost>

  # Disable all SSL from here on
  SSLDisable

  # Define the server configuration default certificate
  SSLServerCert $HOSTNAME.example.com

  # Server configuration default keystore
  Keyfile "/opt/IBM/HTTPServer/conf/$HOSTNAME.example.com.kdb"

  # Default keystore stash file
  SSLStashFile "/opt/IBM/HTTPServer/conf/$HOSTNAME.example.com.sth"
</IfModule>

# Adjust expire time on static elements
<IfModule mod_expires.c>
  # Adjust the expiry period on cached files by adding the following rules
  ExpiresActive On
  <LocationMatch  /*/(nav|static|common/styles|images)/ >
    ExpiresByType application/x-javascript "access plus 1 day"
    ExpiresByType application/javascript "access plus 1 day"
    ExpiresByType text/javascript "access plus 1 day"
    ExpiresByType text/css "access plus 1 day"
    ExpiresByType text/plain "access plus 1 day"
    ExpiresByType text/xsl "access plus 1 day"
    ExpiresByType image/gif "access plus 1 day"
    ExpiresByType image/jpeg "access plus 1 day"
    ExpiresByType image/png "access plus 1 day"
    ExpiresByType image/bmp "access plus 1 day"
    ExpiresByType image/icon "access plus 1 day"
  </LocationMatch>
</IfModule>

# Enable compression of static elements
<IfModule mod_deflate.c>
  setOutputFilter DEFLATE

  # Add the following statements to compress multiple content types used by
  # Lotus® Connections
  # Only the specified MIME types will be compressed.

  AddOutputFilterByType DEFLATE text/html
  AddOutputFilterByType DEFLATE application/xhtml+xml
  AddOutputFilterByType DEFLATE text/plain text/xml
  AddOutputFilterByType DEFLATE application/x-javascript
  AddOutputFilterByType DEFLATE text/css text/javascript
  AddOutputFilterByType DEFLATE application/xml
  AddOutputFilterByType DEFLATE application/atom+xml
  AddOutputFilterByType DEFLATE text/javascript

  # Add the following statement to compress binary content downloaded from
  # Activities to work around a Microsoft Internet Explorer 6 issue with some
  # binary content

  # Add the following statements to specifically indicate that only text/html
  # content should be compressed for older browsers. Uncomment the final line if
  # your environment includes support for Microsoft Internet Explorer 6 SP1 or
  # if you experience web browser hangs or other issues with Microsoft Internet
  # Explorer 6 releases after SP1.
  # Ensure that only text/html content is compressed for older browsers

  BrowserMatch ^Mozilla/4 gzip-only-text/html
  BrowserMatch ^Mozilla/4\.0[678] no-gzip
  BrowserMatch \bMSIE !no-gzip !gzip-only-text/html

  # Uncomment the following line if you encounter freezing issues with Internet Explorer 6
  #BrowserMatch \bMSIE\s6.0 gzip-only-text/html

  # Add the following statement to specifically indicate that image files and
  # binaries must not be compressed to prevent Web browser hangs
  # Ensures that images and executable binaries are not compressed
  SetEnvIfNoCase Request_URI \.(?:gif|jpe?g|png|exe)$ no-gzip dont-vary
</IfModule>

# Enable compression of static elements -- CONTINUED
<IfModule mod_deflate.c>
  # Add the following statement to ensure that proxy servers do not modify the
  # User Agent header needed by the above statements
  # Make sure proxies do not deliver the wrong content
  Header append Vary User-Agent env=!dont-vary
</IfModule>

# Change logout URLs to point to TAM/WS logout URL
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteCond %{REQUEST_URI} /(.*)/ibm_security_logout(.*)
  RewriteCond %{QUERY_STRING} !=logoutExitPage=http://w3.example.com/ihs-index.html
  RewriteRule /(.*)/ibm_security_logout(.*) //ibm_security_logout?logoutExitPage=http://$HOSTNAME.example.com/ihs-index.html [noescape,L,R]
</IfModule>
EOF
echo "Include conf/httpd.conf.include" >> /opt/IBM/HTTPServer/conf/httpd.conf
```

**Server: wcm85-1 wcm85-2**

#### Create SSL keystores

Creating keystore, and import certificates from PKCS#12 keystores.

```
/opt/IBM/HTTPServer/bin/gskcmd -keydb -create -db /opt/IBM/HTTPServer/conf/$HOSTNAME.example.com.kdb -pw passw0rd -type cms -stash
/opt/IBM/HTTPServer/bin/gskcmd -cert -add -db /opt/IBM/HTTPServer/conf/$HOSTNAME.example.com.kdb -pw passw0rd -type cms -label example-ca -file /net/main/srv/common-setup/ssl/cacert.pem -format ascii -trust enable
/opt/IBM/HTTPServer/bin/gskcmd -cert -import -db /net/main/srv/common-setup/ssl/$HOSTNAME.example.com-cert.p12 -target /opt/IBM/HTTPServer/conf/$HOSTNAME.example.com.kdb -pw passw0rd -target_pw passw0rd -type pkcs12 -label $HOSTNAME.example.com -target_type cms
/opt/IBM/HTTPServer/bin/gskcmd -cert -setdefault -db /opt/IBM/HTTPServer/conf/$HOSTNAME.example.com.kdb -label $HOSTNAME.example.com -pw passw0rd -type cms
```

List certificates in keystore

```
/opt/IBM/HTTPServer/bin/gskcmd -cert -list -db /opt/IBM/HTTPServer/conf/$HOSTNAME.example.com.kdb -pw passw0rd -type cms
```

When having to update a renewed certificate in a year:

```
/opt/IBM/HTTPServer/bin/gskcmd -cert -receive -db /opt/IBM/HTTPServer/conf/$HOSTNAME.example.com.kdb -file "/net/main/srv/common-setup/ssl/$HOSTNAME.example.com-cert.pem" -pw passw0rd -type kdb -format ascii -default_cert yes
```

**Server: wcm85-1 wcm85-2**

#### Create custom 500 status page

```
APPLICATION="IBM Web Content Manager"

cat > /opt/IBM/HTTPServer/htdocs/500.html << EOF
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd"><html>    <head> <title>$APPLICATION is currently unavailable</title>    </head>    <body> <p><i>Dear User</i></p>        <p><b>Right now $APPLICATION is shutdown.</b></p> <p>This may be because $APPLICATION has been taken down for maintenance purposes or because we are experiencing an error with $APPLICATION at the moment.</p>        <p><em>We are very sorry for the inconvenience, and we do hope $APPLICATION will be up again soon.</em></p>    </body></html>
EOF
```

**Server: wcm85-1 wcm85-2**

#### Change document root page to redirect to Web Content Manager

```
mv /opt/IBM/HTTPServer/htdocs/index.html /opt/IBM/HTTPServer/htdocs/ihs-index.html

APPLICATION="IBM Web Content Manager"

cat > /opt/IBM/HTTPServer/htdocs/index.html << EOF
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd"><html>    <head> <title>Redirecting to $APPLICATION</title> <meta http-equiv="REFRESH" content="0;URL=/wps/myportal">    </head>    <body> <script type="text/javascript">     window.opener = null; </script>    </body></html>
EOF
```

**Server: wcm85-1 wcm85-2**

#### Set up a nice favicon

`wget -O /opt/IBM/HTTPServer/htdocs/favicon.ico `[`http://www.ibm.com/favicon.ico`](http://www.ibm.com/favicon.ico) 

**Server: wcm85-1 wcm85-2**

#### Restarting IHS

```
/opt/IBM/HTTPServer/bin/apachectl restart
/opt/IBM/HTTPServer/bin/adminctl restart
```

### Adding IHS to WAS Cell

**Server: wcm85-1**

#### Registering IHS

```
WEBSERVER_PREFIX="wcm85"
for i in {1,2}; do
  cat > /tmp/create-${WEBSERVER_PREFIX}-${i}-webserver.py << EOF
result = AdminTask.createUnmanagedNode('[-nodeName ${WEBSERVER_PREFIX}-${i}UnmanagedNode -hostName ${WEBSERVER_PREFIX}-${i}.dmz.example.com -nodeOperatingSystem linux]')
AdminTask.createWebServer('${WEBSERVER_PREFIX}-${i}UnmanagedNode', '[-name webserver1 -templateName IHS -serverConfig [-webPort 80 -serviceName -webInstallRoot /opt/IBM/HTTPServer -webProtocol HTTP -configurationFile -errorLogfile -accessLogfile -pluginInstallRoot /opt/IBM/WebSphere/Plugins -webAppMapping ALL] -remoteServerConfig [-adminPort 8008 -adminUserID ihsadmin -adminPasswd passw0rd -adminProtocol HTTP]]') 

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
  /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/create-${WEBSERVER_PREFIX}-${i}-webserver.py
done
```

**Server: wcm85-1**

#### WAS/WP, and IHS post configuration

```
WEBSERVER_PREFIX="wcm85"
cat > /tmp/create-virtualhosts-and-ihs-servertimeout.py << EOF
cell = AdminControl.getCell()
result = AdminConfig.create('HostAlias', AdminConfig.getid('/Cell:' + cell + '/VirtualHost:default_host/'), '[[port "80"] [hostname "*"]]')
result = AdminConfig.create('HostAlias', AdminConfig.getid('/Cell:' + cell + '/VirtualHost:default_host/'), '[[port "443"] [hostname "*"]]')
webserverPluginSettingsIds = AdminConfig.list('WebserverPluginSettings').splitlines()
for webserverPluginSettingsId in webserverPluginSettingsIds:
  serverIOTimeout = AdminConfig.showAttribute(webserverPluginSettingsId, 'ServerIOTimeout')
  print "modifying ServerOITimeout from " + serverIOTimeout + " to 0"
  result = AdminConfig.modify(webserverPluginSettingsId, '[[ServerIOTimeout "0"]]')

variableSubstitutionEntries = AdminConfig.list('VariableSubstitutionEntry').splitlines()
for variableSubstitutionEntry in variableSubstitutionEntries:
  variableSubstitutionEntrySymbolicName = AdminConfig.showAttribute(variableSubstitutionEntry, "symbolicName")
  if (variableSubstitutionEntrySymbolicName == 'WCM_PORT'):
    result = AdminConfig.modify(variableSubstitutionEntry, '[[value "80"]]')
    print "WCM_PORT has been set to 80"
  if ( variableSubstitutionEntrySymbolicName == 'WCM_HOST' ):
    result = AdminConfig.modify(variableSubstitutionEntry, '[[value "${WEBSERVER_PREFIX}.example.com"]]')
    print "WCM_HOST has been set to ${WEBSERVER_PREFIX}.example.com"

print '+++ saving configuration +++'
result = AdminConfig.save()

dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
result = AdminControl.invoke(dmgr, 'multiSync', '[false]')

cell = AdminControl.getCell()
nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + node + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    generator = AdminControl.completeObjectName('type=PluginCfgGenerator,*')
    print "Generating plugin-cfg.xml for " + webserverName + " on " + node
    result = AdminControl.invoke(generator, 'generate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell +  ' ' + node + ' ' + webserverName + ' false')
    print "Propagating plugin-cfg.xml for " + webserverName + " on " + node
    result = AdminControl.invoke(generator, 'propagate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + node + ' ' + webserverName)
    print "Propagating keyring for " + webserverName + " on " + node
    result = AdminControl.invoke(generator, 'propagateKeyring', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + node + ' ' + webserverName)
    webserverCON = AdminControl.completeObjectName('type=WebServer,*')
    print "Stopping " + webserverName + " on " + node
    result = AdminControl.invoke(webserverCON, 'stop', '[' + cell + ' ' + node + ' ' + webserverName + ']')
    print "Starting " + webserverName + " on " + node
    result = AdminControl.invoke(webserverCON, 'start', '[' + cell + ' ' + node + ' ' + webserverName + ']')

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF

/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/create-virtualhosts-and-ihs-servertimeout.py
```

### Create a milestone backup

**Server: wcm85-1, wcm85-2**

Stop node agent, WAS servers, and IHS servers:

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
/opt/IBM/HTTPServer/bin/apachectl stop
/opt/IBM/HTTPServer/bin/adminctl stop
```

**Server: wcm85-1**

Stop deployment manager:

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
```

**Server: wcm85-1 wcm85-2**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/07_ihs_installed_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
tar cf - Plugins/ | gzip -c > $TARGET/Plugins.tar.gz
tar cf - Toolbox/ | gzip -c > $TARGET/Toolbox.tar.gz
cd /opt/IBM/
tar cf - HTTPServer/ | gzip -c > $TARGET/HTTPServer.tar.gz
```

## Final configuration

### Create JMS resources

**Server: wcm85-1**

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh create-wcm-jms-resources -DuseRemoteEndPoints=true
```

### Tell WAS command line tools to use Java 1.7

**Server: wcm85-1 wcm85-2**

#### Changing SDK for WAS in general

First check that SDK 1.7 is available - just to be sure

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -listAvailable
CWSDK1003I: Available SDKs :
CWSDK1005I: SDK name: 1.6_64
CWSDK1005I: SDK name: 1.7_64
CWSDK1001I: Successfully performed the requested managesdk task.
```

Determine "bitness"

```
if [ "$(uname -m)"=="x86_64" ]; then ARCH=64; else ARCH=32; fi
```

Set the default SDK for command line tools

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -setCommandDefault -sdkname 1.7_${ARCH}
CWSDK1021I: The command default SDK name is now set to 1.7_64.
CWSDK1001I: Successfully performed the requested managesdk task.
```

Change the default SDK for new profiles to 1.7

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -setNewProfileDefault -sdkname 1.7_${ARCH}
CWSDK1022I: New profile creation will now use SDK name 1.7_64.
CWSDK1001I: Successfully performed the requested managesdk task.
```

### Java support for large SSL key sizes

If you applications needs to communicate with services uses large key sizes (above 2K)then you need to install the "Unrestricted JCE Policy files for the IBM SDK for Java" from IBM to avoid getting a "RSA premaster secret error" message in logs etc.

If your application server needs to talk to services using a SSL keysize of more than 2K, or the public SSL certificates for your IHS'es is above 2K, then you need to install the [IBM Unrestricted JCE Policy files](https://www14.software.ibm.com/webapp/iwm/web/reg/pick.do?source=jcesdk&lang=en_US) (pick the "Java 5.0 SR16, Java 6 SR13, Java 6 SR5 (J9 VM2.6), Java 7 SR4, Java 8 GA, and all later releases"), otherwise you'll experience this error, [SSLKeyException: RSA premaster secret error Caused by InvalidKeyException](http://www-01.ibm.com/support/docview.wss?uid=swg21663373).

Also each time you have updated the IBM WebSphere SDK Java, you also need to override the default policy files with the ones from unrestrictedpolicyfiles.zip, downloaded from the link above

**Server: wcm85-1 wcm85-2**

#### Install unrestricted JCE policy files

Java 1.6

```
unzip -o -d /opt/IBM/WebSphere/AppServer/java/jre/lib/security/ /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

Java 1.7

```
unzip -o -d /opt/IBM/WebSphere/AppServer/java_1.7_64/jre/lib/security/  /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

**Server: wcm85-1 wcm85-2**

```
unzip -o -d /opt/IBM/HTTPServer/java/jre/lib/security/ /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

### Performance Tuning

The default values for HEAP sizes, caching etc are applicable for a demonstration environment. Which is typically not sufficient for any other environment be it sandbox, development, test, pre-production and certainly production environments. So tuning is important for just about ANY installations, however tuning is individual for each deployment depending on what the deployment is for, and how it's used.

This means the following default tuning for environment will be so generic, that it won’t really do much good besides as a starting point, and additional performance testing, and tuning is required before going live with an environment. To gain a better understanding of what can be tuned in a Web Content Manager deployment, then please refer to the [Tune your environment](http://www-01.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/mp/install/tune_servers.dita) chapter from the [IBM WebSphere Portal 8.5 Knowledge Center](http://www-01.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/welcome/wp_welcome.html), and the [IBM WebSphere Portal V 8.5 Performance Tuning Guide](https://www-10.lotus.com/ldd/portalwiki.nsf/dx/IBM_WebSphere_Portal_V_8.5_Performance_Tuning_Guide).

But to start with we just rung the new ConfigEngine task that sets the common initial tuning changes to the environment that IBM introduced with WebSphere Portal 8.5.

**Server: wcm85-1, wcm85-2**

#### Running initial portal performance tuning task

Preparing configuration files

```
cp -r \
/opt/IBM/WebSphere/PortalServer/installer/wp.config/config/TuningTask \
/opt/IBM/WebSphere/wp_profile/PortalServer/config
```

Running the task with on an WCM authoring environment

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh \ tune-initial-portal-performance \
-DTuningPropertiesDirectory=/opt/IBM/WebSphere/wp_profile/PortalServer/config/TuningTask \
-DAuthoringServer=true
```

However here are a few additional changes that I normally recommend.

**Server: wcm85-1**

#### Increase size of WebSphere Plugin ESI Cache

```
cat << EOF | su - was -s /bin/sh -c "tee  /tmp/set_esi_cache_size.py"
print 'getting cell name'
cell = AdminControl.getCell()

nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + node + ']').splitlines()
  for webserver in webservers:
    pluginProperties = AdminConfig.list('PluginProperties', webserver)
    print 'enable ESI cache for ' + webserver
    result = AdminConfig.modify(pluginProperties, [['ESIEnable', 'true']])
    print 'increasing ESI cache size to 10240 KB for ' + webserver
    result = AdminConfig.modify(pluginProperties, [['ESIMaxCacheSize', '10240' ]])

print '+++ saving configuration +++'
result = AdminConfig.save()

dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
print 'synchronizing nodes'
result = AdminControl.invoke(dmgr, 'multiSync', '[false]')

nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + node + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    generator = AdminControl.completeObjectName('type=PluginCfgGenerator,*')
    print 'generating plugin-cfg.xml for ' + webserverName + ' on ' + node
    result = AdminControl.invoke(generator, 'generate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell +  ' ' + node + ' ' + webserverName + ' false')
    print 'propagating plugin-cfg.xml for ' + webserverName + ' on ' + node
    result = AdminControl.invoke(generator, 'propagate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + node + ' ' + webserverName)
    print 'propagating keyring for ' + webserverName + ' on ' + node
    result = AdminControl.invoke(generator, 'propagateKeyring', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + node + ' ' + webserverName)
    webserverCON = AdminControl.completeObjectName('type=WebServer,*')
    print 'stopping ' + webserverName + ' on ' + node
    result = AdminControl.invoke(webserverCON, 'stop', '[' + cell + ' ' + node + ' ' + webserverName + ']')
    print 'starting ' + webserverName + ' on ' + node
    result = AdminControl.invoke(webserverCON, 'start', '[' + cell + ' ' + node + ' ' + webserverName + ']')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/set_esi_cache_size.py"
```

**Server: wcm85-1**

#### Use large pages (called Huge pages in Linux)

This is applicable for Linux, and if you're installing on AIX or Windows please refer to the tuning guide for details on how to configure this for your OS.

Set kernel parameter for huge pages

```
cat >> /etc/sysctl.conf << EOT
# For Portal tuning1
vm.nr_hugepages=2048
EOT
```

Reload kernel parameters

```
sysctl -p
```

Check if huge pages is used

```
grep Huge /proc/meminfo
```

Increase mem lock for was user

```
cat >> /etc/security/limits.conf << EOT
was soft memlock 2097152
was hard memlock 2097152
EOT
```

Create script to set WAS configuration

```
cat > /tmp/enable-large-pages.py << EOF
import re

def setJvmGenericArguements(nodeName, serverName, newArgument):
  existingJVMProperties = AdminTask.showJVMProperties('[-nodeName ' + nodeName + ' -serverName ' + serverName + ' -propertyName genericJvmArguments]')
  match = re.search(newArgument, existingJVMProperties)
  if not match:
    print nodeName + '/' + serverName + ' JVM arguement "' + newArgument + '" not found - adding'
    newJVMProperties = existingJVMProperties + ' ' + newArgument
    result = AdminTask.setJVMProperties('[-nodeName ' + nodeName + ' -serverName ' + serverName + ' -genericJvmArguments "' + newJVMProperties + '"]')
  else:
    print nodeName + '/' + serverName + ' JVM on arguement "' + newArgument + '" is already present - skipping'

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')

    print 'enabling large memory pages on ' + server
    setJvmGenericArguements(nodeName, serverName, '-Xlp')

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/enable-large-pages.py
```

**Server: wcm85-1**

#### Additional WebSphere_Portal server tuning

In my experience its also recommended to adjust the JVM nursery size, Transaction Service, and limiting the maximum in session count.

```
cat > /tmp/additional_wp_tuning.py << EOF
import re
wpJvmNurserySize='1024'
wpTransactionServiceTotalTranLifetimeTimeout='600'
wpWebContainerMaxInMemorySessionCount='10000'

def setInMemorySessions(server, inMemorySessions):
  print 'setting max in memory session count to ' + inMemorySessions + ' on ' + server
  tuningParams = AdminConfig.list('TuningParams', server)
  AdminConfig.modify(tuningParams, [['maxInMemorySessionCount', inMemorySessions]])

def setJvmGenericArguements(nodeName, serverName, newArgument):
  existingJVMProperties = AdminTask.showJVMProperties('[-nodeName ' + nodeName + ' -serverName ' + serverName + ' -propertyName genericJvmArguments]')
  match = re.search(newArgument, existingJVMProperties)
  if not match:
    print nodeName + '/' + serverName + ' JVM arguement "' + newArgument + '" not found - adding'
    newJVMProperties = existingJVMProperties + ' ' + newArgument
    result = AdminTask.setJVMProperties('[-nodeName ' + nodeName + ' -serverName ' + serverName + ' -genericJvmArguments "' + newJVMProperties + '"]')
  else:
    print nodeName + '/' + serverName + ' JVM on arguement "' + newArgument + '" is already present - skipping'

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    print 'enabling starting WAS components as needed on ' + server
    AdminConfig.modify(server, '[[provisionComponents true]]')
    print 'setting transaction timeout to ' + wpTransactionServiceTotalTranLifetimeTimeout + ' on ' + server
    AdminConfig.modify(AdminConfig.list('TransactionService', server), '[[totalTranLifetimeTimeout ' + wpTransactionServiceTotalTranLifetimeTimeout + ']]')
    setInMemorySessions(server, wpWebContainerMaxInMemorySessionCount)
    setJvmGenericArguements(nodeName, serverName, '-Xmn' + wpJvmNurserySize + 'm')
print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/configure-wasserverprops.py
```

**Server: wcm85-1**

#### Increase NA, DMGR HEAP size

The default HEAP sizes for the nodeagents, and dmgr JVMs properly isn't sufficient for larger portals that has to handle large deployment packages. So here's how to increase it

```
cat > /tmp/increase_na_and_dmgr_heap.py << EOF
import re
dmgrHeapSizeMax='1024'
dmgrHeapSizeMin='300'
naHeapSizeMax='1024'
naHeapSizeMin='300'

def setJvmGeneralProps(server, generalProps):
  print 'setting general jvm props on ' + server
  jvm = AdminConfig.list('JavaVirtualMachine', server)
  AdminConfig.modify(jvm, generalProps)

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  dmgrs = AdminTask.listServers('[-serverType DEPLOYMENT_MANAGER -nodeName ' + nodeName + ']').splitlines()
  for dmgr in dmgrs:
    setJvmGeneralProps(dmgr, [['initialHeapSize', dmgrHeapSizeMin], ['maximumHeapSize', dmgrHeapSizeMax], ['verboseModeGarbageCollection', 'false']])
  nodeagents = AdminTask.listServers('[-serverType NODE_AGENT -nodeName ' + nodeName + ']').splitlines()
  for nodeagent in nodeagents:
    setJvmGeneralProps(nodeagent, [['initialHeapSize', naHeapSizeMin], ['maximumHeapSize', naHeapSizeMax], ['verboseModeGarbageCollection', 'false']])
print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/increase_na_and_dmgr_heap.py
```

### Security Hardening

**Server: wcm85-1**

#### Removing internal based repository

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh wp-delete-repository -Dfederated.delete.baseentry=o=defaultWIMFileBasedRealm -Dfederated.delete.id=InternalFileRepository
```

**Server: wcm85-1**

#### Change JSESSIONID cookie name

Changing the JSESSIONID cookie name can help with hiding that your platform is a WebSphere Application Server platform.

```
cat > /tmp/changeJsessionIdCookieName.py << EOF
wpJsessionIdCookieName='ExampleCorpSessionID'

def setDefaultCookieName(server, name):
  print 'setting session cookie name to ' + name + ' on ' + server
  cookies = AdminConfig.list('Cookie', server).splitlines()
  for cookie in cookies:
    cookieName = AdminConfig.showAttribute(cookie, 'name')
    AdminConfig.modify(cookie, [['name', name]])

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    setDefaultCookieName(server, wpJsessionIdCookieName)
print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/changeJsessionIdCookieName.py
```

**Server: wcm85-1**

#### Use HTTP caching proxy server for outgoing connections

```
cat > /tmp/set-http-proxy.py << EOF
import re

wpJvmHttpProxyHost='cache.example.com'
wpJvmHttpProxyPort='3128'
wpJvmHttpNonProxyHosts='localhost|127.0.0.1|*.example.com|*.example.lan'

def setJvmCustomProperties(server, jvmCustomProperties):
  print 'setting custom JVM properties on ' + server
  jvm = AdminConfig.list('JavaVirtualMachine', server)
  existingCustomJvmProperties = AdminConfig.list('Property', jvm).splitlines()
  for existingCustomJvmProperty in existingCustomJvmProperties:
    existingCustomJvmPropertyName = AdminConfig.showAttribute(existingCustomJvmProperty, 'name')
    for jvmCustomProperty in jvmCustomProperties:
      if jvmCustomProperty[0][1] == existingCustomJvmPropertyName:
        print 'removing old custom JVM property ' + existingCustomJvmPropertyName
        result = AdminConfig.remove(existingCustomJvmProperty)
  for jvmCustomProperty in jvmCustomProperties:
    print 'setting custom JVM property ' + jvmCustomProperty[0][1] + ' to value ' + jvmCustomProperty[1][1]
    AdminConfig.create('Property', jvm, jvmCustomProperty)

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    setJvmCustomProperties(server, [[['name', 'http.proxyHost'], ['value', wpJvmHttpProxyHost]]])
    setJvmCustomProperties(server, [[['name', 'http.proxyPort'], ['value', wpJvmHttpProxyPort]]])
    setJvmCustomProperties(server, [[['name', 'http.nonProxyHosts'], ['value', wpJvmHttpNonProxyHosts]]])
    setJvmCustomProperties(server, [[['name', 'https.proxyHost'], ['value', wpJvmHttpProxyHost]]])
    setJvmCustomProperties(server, [[['name', 'https.proxyPort'], ['value', wpJvmHttpProxyPort]]])
    setJvmCustomProperties(server, [[['name', 'https.nonProxyHosts'], ['value', wpJvmHttpNonProxyHosts]]])
    setJvmCustomProperties(server, [[['name', 'ftp.proxyHost'], ['value', wpJvmHttpProxyHost]]])
    setJvmCustomProperties(server, [[['name', 'ftp.proxyPort'], ['value', wpJvmHttpProxyPort]]])
    setJvmCustomProperties(server, [[['name', 'ftp.nonProxyHosts'], ['value', wpJvmHttpNonProxyHosts]]])

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/set-http-proxy.py
```

**Server: wcm85-1 wcm85-2**

#### Changing to run WAS servers as runtime user

##### Create user and group

```
groupadd -r was
useradd -c "IBM WebSphere Application Server runtime user" -g was -m -s /bin/false -r was
```

##### Add user to ihs group, so that the nodeagent can update the PLG configuration

```
groupmod -A was ihs
```

##### Change limits configuration from root to was

```
sed -i 's/root             /was              /g' /etc/security/limits.conf
```

**Server: wcm85-1**

##### Changing JVM runtime user

```
cat > /tmp/changepermissions.py << EOF
def setProcessExecution(server, user, group):
  print 'setting java process runtime user to ' + user + ' for ' + server
  processExecution = AdminConfig.list('ProcessExecution', server)
  AdminConfig.modify(processExecution, [['runAsUser', user], ['runAsGroup', group]])
nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    setProcessExecution(server, 'was', 'was')
  servers = AdminTask.listServers('[-nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    if serverName == 'dmgr' or serverName == 'nodeagent':
      setProcessExecution(server, 'was', 'was')
print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/changepermissions.py
```

**Server: wcm85-1**

##### Make a full synchronization of cell

```
cat > /tmp/syncAllNodes.py << EOF
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  nodeCompleteObjectName = AdminControl.completeObjectName('type=NodeSync,node=' + node + ',*')
  if ( nodeCompleteObjectName != '' ):
    nodeAgentCompleteObjectName = AdminControl.completeObjectName('type=ConfigRepository,node=' + node + ',process=nodeagent,*')
    result = AdminControl.invoke(nodeCompleteObjectName, 'sync')
    result = AdminControl.invoke(nodeAgentCompleteObjectName, 'refreshRepositoryEpoch')
    result = AdminControl.invoke(cellCompleteobjectName, 'syncNode', '[' + node + ']')
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/syncAllNodes.py
```

**Server: wcm85-1, wcm85-2**

##### Stop nodeagent, and servers

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
```

**Server: wcm85-1**

##### Stop DMGR

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
```

**Server: wcm85-1**

##### Changing filesystem permissions for dmgr node

```
chown -R was:was /opt/IBM/WebSphere/AppServer/profiles/Dmgr01
```

**Server: wcm85-1, wcm85-2**

##### Changing filesystem permissions for Web Content Manager nodes

```
chown -R was:was /opt/IBM/WebSphere/wp_profile
chown -R was:was /opt/IBM/WebSphere/ConfigEngine
chown -R was:was /opt/IBM/WebSphere/PortalServer
```

**Server: wcm85-1**

##### Start DMGR

```
su - was -s /bin/sh -c /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
```

**Server: wcm85-1, wcm85-2**

##### Start nodeagent

```
su - was -s /bin/sh -c /opt/IBM/WebSphere/wp_profile/bin/startNode.sh
```

**Server: wcm85-1**

#### Preventing cross-site scripting

```
cat > /tmp/xss-config.py << EOF
def HTTPOnlyCookies(server):
  print('Setting httponly option on JSESSIONID cookie')
  wc = AdminConfig.list('WebContainer', server)
  for prop in AdminConfig.list('Property', wc).splitlines():
    if AdminConfig.showAttribute(prop, 'name') == 'com.ibm.ws.webcontainer.httpOnlyCookies':
      AdminConfig.remove(prop)
  AdminConfig.create('Property', wc, [['validationExpression', ''], ['name', 'com.ibm.ws.webcontainer.httpOnlyCookies'], ['description', ''], ['value', 'JSESSIONID'], ['required', 'false']])
 
nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    HTTPOnlyCookies(server)

print "Setting httponly for all cookies custom property for Global Security"
result = AdminTask.setAdminActiveSecuritySettings('[-customProperties[\"com.ibm.ws.security.addHttpOnlyAttributeToCookies=true\"]]')
 
print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/xss-config.py"
```

**Server: wcm85-1, wcm85-2**

#### IBM HTTP Server security hardening

```
cat > /opt/IBM/HTTPServer/conf/httpd-sechard.conf.include << EOF
#
# Ref. http://www.themiddlewareshop.com/2013/09/30/apache-web-server-hardening-and-security/
#

# Etag
# It allows remote attackers to obtain sensitive information like inode number, multipart MIME
# boundary and child process through Etag header. To prevent this vulnerability, let’s implement
# it as below. This is required to fix for PCI compliance
FileETag None
 
# HTTP Request Methods
# HTTP 1.1 protocol support many request methods which may not be required and some of them are
# having potential risk. Typically you may just need GET, HEAD, POST request methods in web
# application, which can be configured in respective Directory directive. Default apache
# configuration support OPTIONS, GET, HEAD, POST, PUT, DELETE, TRACE, CONNECT method in HTTP
# 1.1 protocol.
<Directory />
    # REST API calls might also need PUT, and DELETE
    <LimitExcept GET POST HEAD>
        Deny from all
    </LimitExcept>
</Directory>

# Disable Trace HTTP Request
# By default Trace method is enabled in Apache web server. Having this enabled can allow Cross
# Site Tracing attack and potentially giving an option to hacker to steal cookie information.
# Let’s see how it looks like in default configuration.
TraceEnable off
 
<IfModule mod_headers.c>
    # Set cookie with HttpOnly and Secure flag
    # You can mitigate most of the common Cross Site Scripting attack using HttpOnly and Secure flag
    # in cookie. Without having HttpOnly (and Secure for HTTPS), it is possible to steal or manipulate web
    # application session and cookies and it’s dangerous.
    Header edit Set-Cookie ^(.*)\$ \$1;HttpOnly
     
    # Clickjacking Attack
    # Clickjacking is well known web application vulnerabilities.
    Header always append X-Frame-Options SAMEORIGIN
     
    # X-XSS Protection
    # Cross Site Scripting (XSS) protection can be bypassed in many browsers. You can force apply this
    # protection for web application if it was disabled by the user. This is used by majority of giant
    # web companies like Facebook, twitter, Google, etc.
    Header set X-XSS-Protection "1; mode=block"
</IfModule>
 
<IfModule mod_rewrite.c>
    # Disable HTTP 1.0 Protocol
    # When we talk about security, we should protect as much we can. So why do we use older HTTP
    # version of protocol, let’s disable them as well. HTTP 1.0 has security weakness related to
    # session hijacking. We can disable this by using mod_rewrite module.
    RewriteEngine On
    RewriteCond %{THE_REQUEST} !HTTP/1\.1\$
    RewriteRule .* – [F]
</IfModule>
 
# Timeout value configuration
# By default Apache timed-out value is 300 seconds, which can be victim of Slow Loris attack and
# DoS. To mitigate this you can lower the timeout value to maybe 60 seconds.
Timeout 60

# Prevent access to WCM Login page
<Location /wps/wcm/webinterface/login/login.jsp>
    Order deny,allow
    Deny from all
    Allow from 172.16.226.0/255.255.255.0
</Location>

# Prevent access to XMLAccess interface
<Location /wps/config>
    Order deny,allow
    Deny from all
    Allow from 172.16.226.0/255.255.255.0
</Location>
EOF

echo "Include conf/httpd-sechard.conf.include" >> /opt/IBM/HTTPServer/conf/httpd.conf
```

Also add the following to \<VirtualHost \*:443\> in /opt/IBM/HTTPServer/conf/httpd.conf.include:

```
    <IfModule mod_headers.c>
      Header edit Set-Cookie ^(.*)\$ \$1;HttpOnly;Secure
    </IfModule>
```

**Server: wcm85-1 wcm85-2**

Please keep in mind that if you are going to force users to use HTTPS, then you need to change **/opt/IBM/HTTPServer/conf/httpd-sechard.conf.include**:

```
    Header edit Set-Cookie ^(.*)\$ \$1;HttpOnly
```

to

```
    Header edit Set-Cookie ^(.*)\$ \$1;HttpOnly;Secure
```

By running:

```
sed -i 's/HttpOnly$/HttpOnly;Secure/g' /opt/IBM/HTTPServer/conf/httpd-sechard.conf.include
```

Also add a forced redirection of all HTTP to HTTPS

```
cat >> /opt/IBM/HTTPServer/conf/httpd.conf.include << EOT

# Force all connections to use HTTPS
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteCond %{HTTPS} !=on
  RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI}
</IfModule>
EOT
```

**Server: wcm85-1**

#### Only allow LTPA SSO cookies using SSL connections

```
cat > /tmp/configureVmmToForceSSL.py << EOF
print "forcing single sign-on to use SSL"
result = AdminTask.configureSingleSignon('-requiresSSL true')

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/configureVmmToForceSSL.py"
```

**Server: wcm85-1 wcm85-2**

#### IHS Administration Server encrypted traffic

##### Enable SSL on IHS Administration Server

```
cat >> /opt/IBM/HTTPServer/conf/admin.conf << EOT

# Configure that IHS Administration Server only uses HTTPS
LoadModule ibm_ssl_module     modules/mod_ibm_ssl.so
SSLEnable
Keyfile "/opt/IBM/HTTPServer/conf/${HOSTNAME}.dmz.example.com.kdb"
SSLStashFile "/opt/IBM/HTTPServer/conf/${HOSTNAME}.dmz.example.com.sth"

EOT
/opt/IBM/HTTPServer/bin/adminctl restart
```

**Server: wcm85-1**

##### Configure WAS to communicate with IHS Administration Server using HTTPS

After you have enabled SSL on each IHS server in front of your WAS, then configure WAS to use HTTPS when communicating with the IHS AdminServer.

```
cat > /tmp/enable-ihs-admin-https.py << EOF
webservers = AdminConfig.list('WebServer').splitlines()
for webserver in webservers:
 print 'settings HTTPS for IHS administration server: ' + webserver
 result = AdminConfig.modify(webserver, '[[webserverAdminProtocol "HTTPS"]]')

result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/enable-ihs-admin-https.py"
```

**Server: wcm85-1 wcm85-2**

#### Remove saved passwords from wkplc\*.properties files

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh delete-passwords -DwasPassword=passw0rd"
```

Also remember to delete wkplc parent file

```
rm -f /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

## Audit logging, logging level, and log management

### [Change JVM log rotation](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.i62cnci3lqrn)

### [Change JVM trace level, and log](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.vrbps2daajfo)

### [Change JVM log location](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.67xspnw0fu7u)

### [Enable WAS security auditing](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.ot7ogga26i64)

### [Enable WP Audit Service](https://docs.google.com/document/d/1mn85gaYwJZjgpOeIFTLfDUkmGzV4fLUWi8Zx_64ECVo/edit#bookmark=id.4rm3hxts6xik)

### [Enable Portal Load Monitoring (PLM)](https://docs.google.com/document/d/1mn85gaYwJZjgpOeIFTLfDUkmGzV4fLUWi8Zx_64ECVo/edit#bookmark=id.85ywmtwsj6ug)

## Single sign-on configuration

### [Enable SPNEGO SSO](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.6omrcwoao10e)

### [Enable SAML](https://docs.google.com/document/d/1mn85gaYwJZjgpOeIFTLfDUkmGzV4fLUWi8Zx_64ECVo/edit#bookmark=id.vodev02f0o8t)

## Create web front-end load balancer

### Installing, and configuring IBM WebSphere Edge Component 8.5.5.2

**Server: edge85-1 edge85-2**

#### Installing IBM Edge IPv4/IPv6 Load Balancer (ULB)

```
imcl install com.ibm.websphere.EDGELBIPV4IPV6.v85,'Load Balancer',Dipatcher,'Metric Server','Content Based Routing','Site Selector'\
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/Edge/ULB\
 -installationDirectory /opt/IBM/WebSphere/Edge/ULB\
 -log /tmp/install-edgeulb8552-log.xml\
 -nl en\
 -record /tmp/install-edgeulb8552-response.xml\
 -repositories /net/files/srv/install/edge/8500/lb/ipv6/disk1,\
/net/files/srv/install/wasfps/8552/edge/lb/ipv6\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -showVerboseProgress
```

**Server: edge85-1 edge85-2**

#### Configuring IBM Edge IPv4/IPv6 Load Balancer (ULB)

```
cp /opt/IBM/WebSphere/Edge/ULB/servers/configurations/dispatcher/default.cfg /opt/IBM/WebSphere/Edge/ULB/servers/configurations/dispatcher/default.cfg.original

cat >> /opt/IBM/WebSphere/Edge/ULB/servers/configurations/dispatcher/default.cfg << EOT

dscontrol set loglevel 1
dscontrol set logsize 10485760

dscontrol executor start
dscontrol executor set nfa ${HOSTNAME}.example.com
dscontrol executor nicconfig auto

dscontrol cluster add wcm85.example.com
dscontrol cluster set wcm85.example.com proportions 49 50 1 0

dscontrol port add wcm85.example.com@80 selectionalgorithm connection
dscontrol port set wcm85.example.com@80 staletimeout 6400
dscontrol port set wcm85.example.com@80 weightbound 20

dscontrol server add wcm85.example.com@80@wcm85-1.example.com
dscontrol server set wcm85.example.com@80@wcm85-1.example.com weight 5
dscontrol server add wcm85.example.com@80@wcm85-2.example.com
dscontrol server set wcm85.example.com@80@wcm85-2.example.com weight 14

dscontrol port add wcm85.example.com@443 selectionalgorithm connection
dscontrol port set wcm85.example.com@443 staletimeout 6400
dscontrol port set wcm85.example.com@443 weightbound 20

dscontrol server add wcm85.example.com@443@wcm85-1.example.com
dscontrol server set wcm85.example.com@443@wcm85-1.example.com weight 5
dscontrol server add wcm85.example.com@443@wcm85-2.example.com
dscontrol server set wcm85.example.com@443@wcm85-2.example.com weight 14

dscontrol highavailability heartbeat add edge85-1.example.com edge85-2.example.com
dscontrol highavailability backup add primary=edge85-1.example.com auto 80

dscontrol manager start manager.log 10004

dscontrol advisor start http 80 http_80.log
dscontrol advisor interval http 80 3
dscontrol advisor timeout http 80 30
dscontrol advisor connecttimeout http 80 9
dscontrol advisor receivetimeout http 80 9
dscontrol advisor retry http 80 1

dscontrol advisor start https 443 https_443.log
dscontrol advisor interval https 443 3
dscontrol advisor timeout https 443 30
dscontrol advisor connecttimeout https 443 9
dscontrol advisor receivetimeout https 443 9
dscontrol advisor retry https 443 1
EOT

/opt/IBM/WebSphere/Edge/ULB/bin/dsserver
/opt/IBM/WebSphere/Edge/ULB/bin/dscontrol status
/opt/IBM/WebSphere/Edge/ULB/bin/dscontrol server report wcm85.example.com@80@
/opt/IBM/WebSphere/Edge/ULB/bin/dscontrol server report wcm85.example.com@443@
```

**Server: wcm85-1 wcm85-2**

#### Add Edge cluster IP to webservers loopback device

```
ip -4 addr add $(host wcm85.example.com | sed 's/^.*has address //g')/32 dev lo
```

## Creating SysV start-stop scripts

### WebSphere Application Servers

**Server: wcm85-1**

```
/opt/IBM/WebSphere/AppServer/bin/wasservice.sh \
-add ${HOSTNAME}-A-CellManager01-dmgr \
-serverName dmgr \
-profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 \
-userid was \
-wasHome /opt/IBM/WebSphere/AppServer \
-stopArgs "-username wasadmin -password passw0rd"
```

If you DON’T want the WAS servers to start at boot then run:

```
chkconfig ${HOSTNAME}-A-CellManager01-dmgr_was.init off
```

**Server: wcm85-1, wcm85-2**

```
/opt/IBM/WebSphere/AppServer/bin/wasservice.sh \
-add ${HOSTNAME}-B-Node01-nodeagent \
-serverName nodeagent \
-profilePath /opt/IBM/WebSphere/wp_profile \
-userid was -wasHome /opt/IBM/WebSphere/AppServer \
-stopArgs "-username wasadmin -password passw0rd"

/opt/IBM/WebSphere/AppServer/bin/wasservice.sh \
-add ${HOSTNAME}-C-Node01-WebSphere_Portal \
-serverName WebSphere_Portal \
-profilePath /opt/IBM/WebSphere/wp_profile \
-userid was \
-wasHome /opt/IBM/WebSphere/AppServer \
-stopArgs "-username wasadmin -password passw0rd"

/opt/IBM/WebSphere/AppServer/bin/wasservice.sh \
-add ${HOSTNAME}-D-Node01Cell-server1 \
-serverName server1 \
-profilePath /opt/IBM/WebSphere/AppServer/profiles/cw_profile \
-stopArgs "-username wpsadmin_local -password passw0rd"
chkconfig ${HOSTNAME}-D-Node01Cell-server1_was.init off
```

If you DON’T want the WAS servers to start at boot then run:

```
chkconfig ${HOSTNAME}-C-Node01-WebSphere_Portal_was.init off
chkconfig ${HOSTNAME}-B-Node01-nodeagent_was.init off
```

**Server: wcm85-1, wcm85-2**

The su command in the WAS SysV scripts is broken, so here's how to fix it.

```
sed -i 's|su -c "\\"${startCmd}\\" \\"${SERVERNAME}\\" ${STARTARGS} $@" ${RUNASUSER}|su - ${RUNASUSER} -s /bin/sh -c "\\"${startCmd}\\" \\"${SERVERNAME}\\" ${STARTARGS} $@"|' /etc/init.d/*_was.init
sed -i 's|su -c "\\"${stopCmd}\\" \\"${SERVERNAME}\\" ${STOPARGS} $@" ${RUNASUSER}|su - ${RUNASUSER} -s /bin/sh -c "\\"${stopCmd}\\" \\"${SERVERNAME}\\" ${STOPARGS} $@"|' /etc/init.d/*_was.init
```

### IBM HTTP Servers

**Server: wcm85-1 wcm85-2**

First create the SysV scripts for IBM HTTP Server,  and IBM HTTP Administration Server.

```
cat > /etc/init.d/ihs << EOF
#!/bin/sh
#
# Copyright (c) 2008 International Business Machines Corp.
#
# AUTHOR: Valdemar Lemche (DK20563) <valdemar@lemche.net>
#
# DESCRIPTION:
# SysV init scripts for start/stop of IBM HTTP Server.
#
### BEGIN INIT INFO
# Provides:       ihs
# Required-Start: \$network
# X-UnitedLinux-Should-Start: network
# Required-Stop:  \$network
# Default-Start:  2 3 5
# Default-Stop:   0 1 6
# Description:    IBM HTTP Server
### END INIT INFO


### CHANGE THESE VARIABLES TO FIT YOUR ENVIRONMENT ###

IHS_HOME="/opt/IBM/HTTPServer"



### DON'T CHANGE ANYTHING BELOW UNLESS YOU KNOW WHAT YOU'RE DOING ###

if [ ! -x \${IHS_HOME}/bin/apachectl ]; then
       echo "\${IHS_HOME}/bin/apachectl is missing";
       exit 1;
fi;

LOG="/var/log/rcihs.log"

case "\$1" in
    start)
        echo "\`date\` *** start requested ***" > \${LOG} 2>&1
        printf "Starting IBM HTTP Server:"
        printf " apachectl"
        \${IHS_HOME}/bin/apachectl start >> \${LOG} 2>&1
        echo "."
        echo "\`date\` *** start completed ***" >> \${LOG} 2>&1
        ;;
    stop)
        echo "\`date\` *** shutdown requested ***" > \${LOG} 2>&1
        printf "Stopping IBM HTTP Server:"
        printf " apachectl"
        \${IHS_HOME}/bin/apachectl stop >> \${LOG} 2>&1
        echo "."
        echo "\`date\` *** shutdown completed ***" >> \${LOG} 2>&1
        ;;
    restart)
        \$0 stop
        \$0 start
        ;;
    status)
        \${IHS_HOME}/bin/apachectl status
        ;;
    *)
        echo "Usage: \$0 {start|stop|restart|status}"
        exit 1
        ;;
esac

exit 0
EOF

cat > /etc/init.d/ihs-admin << EOF
#!/bin/sh
#
# Copyright (c) 2008 International Business Machines Corp.
#
# AUTHOR: Valdemar Lemche (DK20563) <valdemar@lemche.net>
#
# DESCRIPTION:
# SysV init scripts for start/stop of IBM HTTP Administrative Server.
#
### BEGIN INIT INFO
# Provides:       ihs-admin
# Required-Start: \$network \$ihs
# X-UnitedLinux-Should-Start: network ihs
# Required-Stop:  \$network \$ihs
# Default-Start:  2 3 5
# Default-Stop:   0 1 6
# Description:    IBM HTTP Administrative Server
### END INIT INFO


### CHANGE THESE VARIABLES TO FIT YOUR ENVIRONMENT ###

IHS_HOME="/opt/IBM/HTTPServer"



### DON'T CHANGE ANYTHING BELOW UNLESS YOU KNOW WHAT YOU'RE DOING ###

if [ ! -x \${IHS_HOME}/bin/adminctl ]; then
       echo "\${IHS_HOME}/bin/adminctl is missing";
       exit 1;
fi;

LOG="/var/log/rcihs-admin.log"

case "\$1" in
    start)
        echo "\`date\` *** start requested ***" > \${LOG} 2>&1
        printf "Starting IBM HTTP Administrative Server:"
        printf " adminctl"
        \${IHS_HOME}/bin/adminctl start >> \${LOG} 2>&1
        echo "."
        echo "\`date\` *** start completed ***" >> \${LOG} 2>&1
        ;;
    stop)
        echo "\`date\` *** shutdown requested ***" > \${LOG} 2>&1
        printf "Stopping IBM HTTP Administrative Server:"
        printf " adminctl"
        \${IHS_HOME}/bin/adminctl stop >> \${LOG} 2>&1
        echo "."
        echo "\`date\` *** shutdown completed ***" >> \${LOG} 2>&1
        ;;
    restart)
        \$0 stop
        \$0 start
        ;;
    status)
        \${IHS_HOME}/bin/adminctl status
        ;;
    *)
        echo "Usage: \$0 {start|stop|restart|status}"
        exit 1
        ;;
esac

exit 0
EOF
```

Make them executable

```
chmod +x /etc/init.d/ihs
chmod +x /etc/init.d/ihs-admin
```

And finally define that they should start at system boot

```
chkconfig ihs onchkconfig ihs-admin on
```

### IBM WebSphere Edge ULB Component

**Server: edge85-1 edge85-2**

First create the SysV scripts for IBM Edge ULB server.

```
cat > /etc/init.d/edge-ulb << EOF
#!/bin/sh
#
# Copyright (c) 2014 International Business Machines Corp.
#
# AUTHOR: Valdemar Lemche (DK20563) <valdemar@lemche.net>
#
# DESCRIPTION:
# SysV init scripts for start/stop of IBM WebSphere Edge Component.
#
### BEGIN INIT INFO
# Provides:       edge-ulb
# Required-Start: \$network
# X-UnitedLinux-Should-Start: network
# Required-Stop:  \$network
# Default-Start:  2 3 5
# Default-Stop:   0 1 6
# Description:    IBM WebSphere Edge Component
### END INIT INFO


### CHANGE THESE VARIABLES TO FIT YOUR ENVIRONMENT ###

EDGE_ULB_HOME="/opt/IBM/WebSphere/Edge/ULB"



### DON'T CHANGE ANYTHING BELOW UNLESS YOU KNOW WHAT YOU'RE DOING ###

if [ ! -x \${EDGE_ULB_HOME}/bin/dsserver ]; then
        echo "\${EDGE_ULB_HOME}/bin/dsserver is missing";
        exit 1;
fi;

LOG="/var/log/rculbedge.log"

case "\$1" in
    start)
        echo "`date` *** start requested ***" > \${LOG} 2>&1
        printf "Starting IBM WebSphere Edge ULB Components:"
        printf " dsserver"
        \${EDGE_ULB_HOME}/bin/dsserver >> \${LOG} 2>&1
        echo "."
        echo "`date` *** start completed ***" >> \${LOG} 2>&1
        ;;
    stop)
        echo "`date` *** shutdown requested ***" > \${LOG} 2>&1
        printf "Stopping IBM WebSphere Edge ULB Component Manager:"
        printf " dscontrol manager"
        \${EDGE_ULB_HOME}/bin/dscontrol manager stop >> \${LOG} 2>&1
        echo "."
        printf "Stopping IBM WebSphere Edge ULB Component Executor:"
        printf " dscontrol executor"
        \${EDGE_ULB_HOME}/bin/dscontrol executor stop >> \${LOG} 2>&1
        echo "."
        printf "Stopping IBM WebSphere Edge ULB Component Server:"
        printf " dsserver"
        \${EDGE_ULB_HOME}/bin/dsserver stop >> \${LOG} 2>&1
        echo "."
        echo "`date` *** shutdown completed ***" >> \${LOG} 2>&1
        ;;
    restart)
        \$0 stop
        \$0 start
        ;;
    status)
        \${EDGE_ULB_HOME}/bin/dscontrol status
        ;;
    *)
        echo "Usage: \$0 {start|stop|restart|status}"
        exit 1
        ;;
esac

exit 0
EOF
```

Make it executable

```
chmod +x /etc/init.d/edge-ulb
```

And finally define that they should start at system boot

```
chkconfig edge-ulb on
```

**Server: wcm85-1 wcm85-2**

First create the SysV scripts for IBM WebSphere Edge ULB loopback configuration.

```
cat > /etc/init.d/edge-ulb-loopback << EOF
#!/bin/sh
#
# Copyright (c) 2014 International Business Machines Corp.
#
# AUTHOR: Valdemar Lemche (DK20563) <valdemar@lemche.net>
#
# DESCRIPTION:
# SysV init scripts for add/remove of loopback address for IBM WebSphere Edge ULB.
#
### BEGIN INIT INFO
# Provides:       edge-ulb-loopback
# Required-Start: \$network
# X-UnitedLinux-Should-Start: network
# Required-Stop:  \$network
# Default-Start:  2 3 5
# Default-Stop:   0 1 6
# Description:    IBM WebSphere Edge ULB loopback configuration
### END INIT INFO


### CHANGE THESE VARIABLES TO FIT YOUR ENVIRONMENT ###

ULB_HOST="wcm85.example.com"



### DON'T CHANGE ANYTHING BELOW UNLESS YOU KNOW WHAT YOU'RE DOING ###

if [ ! -x /sbin/ip ]; then
       echo "/sbin/ip is missing";
       exit 1;
fi;

LOG="/var/log/rcedge-ulb-loopback.log"
ULB_HOST_IP=\$(host \$ULB_HOST | sed 's/^.*has address //g')

case "\$1" in
    start)
        echo "\`date\` *** start requested ***" > \${LOG} 2>&1
        printf "Adding Edge Cluter IP to loopback:"
        printf " ip"
        ip -4 addr add \${ULB_HOST_IP}/32 dev lo >> \${LOG} 2>&1
        echo "."
        echo "\`date\` *** start completed ***" >> \${LOG} 2>&1
        ;;
    stop)
        echo "\`date\` *** shutdown requested ***" > \${LOG} 2>&1
        printf "Removing Edge Cluter IP to loopback:"
        printf " ip"
        ip -4 addr delete \${ULB_HOST_IP}/32 dev lo >> \${LOG} 2>&1
        echo "."
        echo "\`date\` *** shutdown completed ***" >> \${LOG} 2>&1
        ;;
    restart)
        \$0 stop
        \$0 start
        ;;
    status)
        /sbin/ip address list lo
        ;;
    *)
        echo "Usage: \$0 {start|stop|restart|status}"
        exit 1
        ;;
esac

exit 0
EOF
```

Make it executable

```
chmod +x  /etc/init.d/edge-ulb-loopback
```

And finally define that they should start at system boot

```
chkconfig edge-ulb-loopback on
```

## Optional tasks

### [Enable Light mode](https://docs.google.com/document/d/1mn85gaYwJZjgpOeIFTLfDUkmGzV4fLUWi8Zx_64ECVo/edit#bookmark=id.nb761a7szj27)

### [Step-Up and Remember me](https://docs.google.com/document/d/1mn85gaYwJZjgpOeIFTLfDUkmGzV4fLUWi8Zx_64ECVo/edit#bookmark=id.54ux56uuidd3)

### [Allow users with special characters to log in](https://docs.google.com/document/d/1mn85gaYwJZjgpOeIFTLfDUkmGzV4fLUWi8Zx_64ECVo/edit#bookmark=id.ukqtfar70y45)

### Increase session timeout

WCM users are often using the environment all day, but tends to get annoyed with they have to login after 30 minutes of inactivity. So it's normally good courtesy to set the timeout to 10 hours.

**Server: wcm85-1**

```
cat > /tmp/increase_session_timeout.py << EOF
def setLTPATimeout(timeout):
  print 'setting LTPA timeout to ' + timeout
  ltpa = AdminConfig.list('LTPA')
  AdminConfig.modify(ltpa, '[[timeout ' + timeout + ']]')

def setSessionTuning(server, timeout, inMemorySessions):
  print 'setting session timeout to ' + timeout + ' minutes and max in memory session count to ' + inMemorySessions + ' on ' + server
  tuningParams = AdminConfig.list('TuningParams', server)
  AdminConfig.modify(tuningParams, [['invalidationTimeout', timeout], ['maxInMemorySessionCount', inMemorySessions]])

setLTPATimeout('600')
nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    setSessionTuning(server, '600', '10000')

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF

su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/increase_session_timeout.py"
```

### Configure syndication with rendering environment

**Server: wcm85-1**

Allow WCM to trust the rendering environment WAS internal certificates

```
cat > /tmp/retrieve-rendering-ssl-root-ca.py << EOF
host = 'wp85-1.example.com'
port = '10042'

cell = AdminControl.getCell()

print 'import the root certificate from ' + host + ' on port ' + port
result = AdminTask.retrieveSignerFromPort('[-keyStoreName CellDefaultTrustStore -keyStoreScope (cell):' + cell + ' -host ' + host + ' -port ' + port + ' -certificateAlias ' + host + '-root-ca -sslConfigName CellDefaultSSLSettings -sslConfigScopeName (cell):' + cell + ' ]') 

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
result = AdminControl.invoke(dmgr, 'multiSync', '[false]')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password $wasadmin_pwd -f /tmp/retrieve-rendering-ssl-root-ca.py"
```

**Server: wp85-1**

Tell rendering environment to trust the authoring (WCM) environment WAS internal certificates

```
cat > /tmp/retrieve-authoring-ssl-root-ca.py << EOF
host = 'wcm85-1.example.com'
port = '10042'

cell = AdminControl.getCell()

print 'import the root certificate from ' + host + ' on port ' + port
result = AdminTask.retrieveSignerFromPort('[-keyStoreName CellDefaultTrustStore -keyStoreScope (cell):' + cell + ' -host ' + host + ' -port ' + port + ' -certificateAlias ' + host + '-root-ca -sslConfigName CellDefaultSSLSettings -sslConfigScopeName (cell):' + cell + ' ]') 

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
result = AdminControl.invoke(dmgr, 'multiSync', '[false]')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password $wasadmin_pwd -f /tmp/retrieve-authoring-ssl-root-ca.py"
```

**Server: wp85-1**

Create a credential vault slot

```
cat > /tmp/CreateVaultSlot-SyndicationUser.xml << EOF
<?xml version="1.0" encoding="UTF-8"?>
<request
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="PortalConfig_8.5.0.xsd"
    type="update" create-oids="true">

    <!-- Sample for creating a new credential vault slot. This script creates a     -->
    <!-- credential vault resource and a shared slot in the Default Admin Segment   -->
    <portal action="locate">
         <credential-segment action="locate" adapter-type="default" name="DefaultAdminSegment" 
             user-mapped="false">
             <description>Default Admin Segment</description>
             <credential-slot action="update" active="false" name="SyndicationUser"
                 resource="syndication-resource" secrettype="userid-password" system="true">
                 <localedata locale="en">
                     <description>used for syndicator and subscriber pair</description>
                 </localedata>
                 <password-secret action="create" external-id="wpsadmin"
                     user="uid=wpsadmin,ou=users,o=example">passw0rd</password-secret>
             </credential-slot>
         </credential-segment>
    </portal>
</request>
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/PortalServer/bin/xmlaccess.sh -in /tmp/CreateVaultSlot-SyndicationUser.xml -out /tmp/CreateVaultSlot-SyndicationUser-out.xml -url http://localhost:10039/wps/config -user wpsadmin -password passw0rd"
```

**Server: wp85-1**

Create a syndication pair

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh \
-DWasPassword=passw0rd \
-DPortalAdminPwd=passw0rd \
run-wcm-admin-task-subscribe-now \
-Dsyndicator=https://wcm85-1.example.com:10042/wps/wcm \
-DvaultSlotName=SyndicationUser \
-DsyndicatorName=ExampleLibrary \
-DsubscriberName=ExampleLibrary \
-DisEnabled=true \
-DupdateAfterCreation=true \
-DliveItems=ExampleLibrary \
-Dmode=configured"
```

### Content as a Service

**Server: wcm85-1**

Its very easy ...

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh install-caas -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh install-caas-vp -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
```

**Server: client**

Check that CAAS works using a client by opening [http://wp85ihs-1.dmz.example.com/wps/myportal/caas?current=true&urile=wcm:path:/Web Content/Articles/Sample Article](http://wp85ihs-1.dmz.example.com:80/wps/myportal/caas?current=true&urile=wcm:path:/Web)

## Troubleshooting tools

### [IBM Health Center](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.h7tqtxw9s7f)

### [IBM Portal Log Analyzer](https://docs.google.com/document/d/1mn85gaYwJZjgpOeIFTLfDUkmGzV4fLUWi8Zx_64ECVo/edit#bookmark=id.i09cglu83h90)

### [IBM WebSphere Portal 8.5 Cache Viewer](https://docs.google.com/document/d/1mn85gaYwJZjgpOeIFTLfDUkmGzV4fLUWi8Zx_64ECVo/edit#bookmark=id.oxq4sl4klpdx)

### [IBM Log Viewer Portlet for WebSphere Portal](https://docs.google.com/document/d/1mn85gaYwJZjgpOeIFTLfDUkmGzV4fLUWi8Zx_64ECVo/edit#bookmark=id.4csqswvopk8u)

### IBM Support Tools portlet for Lotus WCM

The [WCM Support Tools](http://www.ibm.com/developerworks/lotus/documentation/webcontentmanagement/supportportlet/) provides an assortment of tools that are useful in troubleshooting content related issues.

Download [WCM Support Tools](https://greenhouse.lotus.com/plugins/plugincatalog.nsf/assetDetails.xsp?action=editDocument&documentId=AE2BB2412F20AA318525772E006F7014) from IBM Greenhouse, unpack it into **/net/files/install/srv/wcm/WCMSupportToolsPortlet**.

**Server: wcm85-1**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/install-WCMSupportTools80.xml"
<?xml version="1.0" encoding="UTF-8"?>
<request build="20151019-0626" type="update" version="8.5.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_8.5.0.xsd">
    <portal action="locate">
        <web-app action="update" active="true" domain="rel" objectid="Z1_2QL614C0MGLNA0A3MOD5PU3000" removable="true" uid="wcmsupport.WCMSupportTools.26e0076942.webmod">
            <url>file:///net/files/srv/install/wcm/WCMSupportToolsPortlet/WCMSupportTools80.war</url>
            <context-root>/wps/PA_WCMSupportTools</context-root>
            <display-name>PA_WCMSupportTools</display-name>
            <access-control externalized="false" owner="uid=wpsadmin,ou=users,o=example" private="false"/>
            <servlet action="update" active="true" domain="rel" name="WCMSupportTools" objectid="ZV_2QL614C0MGLNA0A3MOD5PU3002" remote-cache-dynamic="false"/>
            <portlet-app action="update" active="true" defaultlocale="en" domain="rel" name="wcmsupport.WCMSupportTools.26e0076942" objectid="Z2_2QL614C0MGLNA0A3MOD5PU3004" uid="wcmsupport.WCMSupportTools.26e0076942">
                <access-control externalized="false" owner="uid=wpsadmin,ou=users,o=example" private="false"/>
                <portlet action="update" active="true" defaultlocale="en" domain="rel" name="WCMSupportTools" objectid="Z3_2QL614C0MGLNA0A3MOD5PU3006" provided="false" servletref="ZV_2QL614C0MGLNA0A3MOD5PU3002">
                    <access-control auth-level="default" externalized="false" owner="uid=wpsadmin,ou=users,o=example" private="false"/>
                </portlet>
            </portlet-app>
        </web-app>
        <content-node action="update" active="true" allportletsallowed="true" content-parentref="Z6_00000000000000A0BR2B300GE4" create-type="explicit" domain="rel" objectid="Z6_2QL614C0MGLNA0A3MOD5PU30G4" ordinal="275" themeref="undefined" type="page" uniquename="ibm.portal.WCM Support Tools">
            <supported-markup markup="html" update="set"/>
            <localedata locale="en">
                <title>WCM Support Tools</title>
            </localedata>
            <parameter name="com.ibm.portal.IgnoreAccessControlInCaches" type="string" update="set"><![CDATA[false]]></parameter>
            <parameter name="com.ibm.portal.bookmarkable" type="string" update="set"><![CDATA[true]]></parameter>
            <parameter name="com.ibm.portal.feed.remote-cache-expiry" type="string" update="set"><![CDATA[86400]]></parameter>
            <parameter name="com.ibm.portal.friendly.name" type="string" update="set"><![CDATA[wcmsupporttools]]></parameter>
            <parameter name="com.ibm.portal.remote-cache-expiry" type="string" update="set"><![CDATA[86400]]></parameter>
            <parameter name="com.ibm.portal.remote-cache-scope" type="string" update="set"><![CDATA[NON-SHARED]]></parameter>
            <access-control auth-level="default" externalized="false" owner="uid=wpsadmin,ou=users,o=example" private="false"/>
            <content-mapping-info has-system-mapping="false"/>
            <component action="update" active="true" deletable="undefined" domain="rel" modifiable="undefined" objectid="Z7_2QL614C0MGLNA0A3MOD5PU30G2" ordinal="65536" orientation="H" skinref="undefined" type="container" width="undefined">
                <component action="update" active="true" deletable="undefined" domain="rel" modifiable="undefined" objectid="Z7_2QL614C0MGLNA0A3MOD5PU30G6" ordinal="65536" orientation="V" skinref="undefined" type="container" width="undefined">
                    <component action="update" active="true" deletable="undefined" domain="rel" modifiable="undefined" objectid="Z7_2QL614C0MGLNA0A3MOD5PU30G5" ordinal="65536" skinref="undefined" type="control" width="undefined">
                        <portletinstance action="update" domain="rel" objectid="Z5_2QL614C0MGLNA0A3MOD5PU30G3" portletref="Z3_2QL614C0MGLNA0A3MOD5PU3006"/>
                    </component>
                </component>
            </component>
        </content-node>
    </portal>
</request>
EOF
```

**Server:**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/PortalServer/bin/xmlaccess.sh \
-in /tmp/install-WCMSupportTools80.xml \
-user wpsadmin \
-password passw0rd \
-out /tmp/install-WCMSupportTools80-out.xml \
-url http://localhost:10039/wps/config"
```

### Reset WCM event log

**Server: wcm85-1**

Set custom properties for WCM WCMConfigService resource environment provider to allow event log resets

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/allowResetEventlog.py"
def setResourceEnvironmentProviderProperty(id, name, value):
  print 'Setting resource environment provider custom property, ' + id + ' - name: ' + name + ', value: ' + value
  j2eePropertySetId = AdminConfig.getid(id + 'J2EEResourcePropertySet//')
  j2eePropertyIds = AdminConfig.list('J2EEResourceProperty', j2eePropertySetId)
  if len(j2eePropertyIds) > 0:
    j2eePropertyIds = j2eePropertyIds.splitlines()
    for j2eePropertyId in j2eePropertyIds:
      j2eePropertyName = AdminConfig.showAttribute(j2eePropertyId, 'name')
      if j2eePropertyName == name:
        AdminConfig.modify(j2eePropertyId, [['value', value]])
        return
  AdminConfig.create('J2EEResourceProperty', j2eePropertySetId, [['name', name], ['value', value]])
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WCM WCMConfigService/', 'connect.businesslogic.module.reseteventlog.class', 'com.ibm.workplace.wcm.services.eventlog.ResetEventLogModule')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WCM WCMConfigService/', 'connect.businesslogic.module.reseteventlog.remoteaccess', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WCM WCMConfigService/', 'connect.businesslogic.module.reseteventlog.autoload', 'false')

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/allowResetEventlog.py"
```

**Server: wcm85-1**

Restart cluster

```
cat > /tmp/clusterRippleStart.py << EOF
cell = AdminControl.getCell()
clusterName = 'PortalCluster'
print 'performing ripple start of cluster: ' + clusterName
clusterCompleteObjectName = AdminControl.completeObjectName('cell=' + cell + ',type=Cluster,name=' + clusterName + ',*')
result = AdminControl.invoke(clusterCompleteObjectName, 'rippleStart')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password $wasadmin_pwd -f /tmp/clusterRippleStart.py"
```

**Server: wcm85-1**

Reset the event log for each library

```
for library in {Web Content,PortalContent}; do
  log "issuing online wcm event log reset for library $library"
  su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh run-wcm-admin-task-reset-event-log -Dlibrary=$library -Dfix=true -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
  echo "waitng for event log to be rebuilt for library $library"
  PATTERN="EventLogServi I   Completed rebuild event log background task for library $library"
  tail -f /opt/IBM/WebSphere/wp_profile/logs/WebSphere_Portal/SystemOut.log | while read LINE; do echo $LINE | grep -i \"$PATTERN\" && kill $$
done
```

### Clear WCM memory cache

**Server: wcm85-1**

Run CE task to clear cache

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh action-wcm-clear-cache-all -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
```

### Clear WCM disk cache

If you are experiencing problems with content not being displayed, then it can point to a corrupted WCM disk cache. This is a fairly safe thing to do, but it is not meant to be run as a "knee-jerk" reaction.

**Server: wcm85-1, wcm85-2**

Stop WCM server

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/stopServer.sh WebSphere_Portal -username wasadmin -password passw0rd"
```

**Server: wcm85-1, wcm85-2**

Delete local cache

```
rm -fr /opt/IBM/WebSphere/wp_profile/PortalServer/jcr/binaryValues/cache/PortalContent/*
```

**Server: wcm85-1, wcm85-2**

Start WCM server

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/startServer.sh WebSphere_Portal"
```

# Updating environment

## [Update latest Installation Manager](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.upeivgk08ekj)

*WARNING! I'm not able to install WP8500CF5 with 1.8.2.0 - The filesystems just becomes unwritable during the installation, and I end up with hundreds of lost files in lost+found. There was no problem with CF01 to CF04.*

## [Updating WebSphere Application Server components](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.l26pghvgel0q)

WAS components cannot be updated while any servers run on the server being updated. However you don’t have to stop the entire cluster, but should only bring down one server, and then start up the servers after the FP installation have completed.

In regard to WebSphere Portal it's a little more complicated, and requires a lot more steps which have been documented in detail further down.

## [Updating database client](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.g435dvukwxev)

## Updating applications

# [Installing IBM WebSphere Portal/Web Content Management 8.5.0.0 CF](https://docs.google.com/document/d/1mn85gaYwJZjgpOeIFTLfDUkmGzV4fLUWi8Zx_64ECVo/edit#bookmark=id.grhtq69lrm7z)

# Links

- [WAS 8.5.5 Product Documentation](https://www-01.ibm.com/support/knowledgecenter/SSEQTP_8.5.5/as_ditamaps/was855_welcome_base_dist_iseries.html?lang=en)
- [WP/WCM 8.5 Product Documentation](https://www-01.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/welcome/wp_welcome.html?lang=en)
- [Fixpacks and fixes for Web Content Manager](http://www-01.ibm.com/support/docview.wss?uid=swg27007603)
- [WP/WCM 8.5.0.0 CF Standalone installation instructions](http://www-10.lotus.com/ldd/portalwiki.nsf/xpDocViewer.xsp?lookupName=Combined+Cumulative+Fix+Readme+V8.5.0.0#action=openDocument&res_title=IBM_WebSphere_Portal_V8.5.0.0_combined_cumulative_fix_instructions_cluster_cf8500&content=pdcontent)

  /
