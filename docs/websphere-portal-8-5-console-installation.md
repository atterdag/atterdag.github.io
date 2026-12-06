# IBM WebSphere Portal 8.5 Console Installation

*Installing IBM WebSphere Portal 8.5.0.0 CF14 on WAS 8.5.5.11 using only commands*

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

| **Purpose**          | **User name**        | **Password** | **Context** |
|----------------------|----------------------|--------------|-------------|
| WAS Server ID        | wasadmin             | passw0rd     | LDAP/VMM    |
| Portal Administrator | wpsadmin             | passw0rd     | LDAP/VMM    |
| Kerberos SPN user    | krb_wp85@EXAMPLE.LAN | passw0rd     | AD          |
| WAS Super user       | iscadmin             | passw0rd     | LDAP/VMM    |
| WAS runtime user     | was                  | *\[none\]*   | OS          |
| IHS runtime user     | ihs                  | *\[none\]*   | OS          |

#### General Group Informations

| **Purpose**           | **Group name** | **Members** | **Context** |
|-----------------------|----------------|-------------|-------------|
| WAS Adminstrators     | wasadmins      | dilbert     | LDAP/VMM    |
| Portal Administrators | wpsadmins      | wasadmins   | LDAP/VMM    |
| WAS Monitors          | wasmonitors    |             | LDAP/VMM    |
| WAS runtime group     | was            | was         | OS          |
| IHS runtime group     | ihs            | ihs         | OS          |

## Network Environment:

### Nodes:

| **Purpose** | **FQDN** | **Aliases** |
|----|----|----|
| Primary Portal Server and deployment manager | wp85-1.example.com |  |
| Additional Portal Server | wp85-2.example.com |  |
| Web Frontend | wp85ihs-1.dmz.example.com |  |
| Web Frontend | wp85ihs-2.dmz.example.com |  |
| Load Balancer | edge85-1.example.com |  |
| Load Balancer | edge85-2.example.com |  |
| Edge Cluster IP | wp85.example.com | www.example.com |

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
| wp85 | 172.16.226.90 |  |  |
| wp85-1 | 172.16.226.91 |  |  |
| wp85-2 | 172.16.226.92 |  |  |
| wp85ihs-1 | 172.16.226.88 |  |  |
| wp85ihs-2 | 172.16.226.89 |  |  |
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
| **JDBC String:** | jdbc:db2://db2.example.com:50001/WP85DB:returnAlias=0; |
| **JDBC driver class path:** | /opt/ibm/db2/V10.5/java/db2jcc4.jar:/opt/ibm/db2/V10.5/java/db2jcc_license_cu.jar |
| **JDBC java class:** | com.ibm.db2.jcc.DB2Driver |
| **JDBC provider name:** | wpdbJDBC_db2 |
| **DB Configuration username:** | db2usr1 |
| **DB Configuration password:** | passw0rd |

#### Databases:

| **Datasource:** | **Database:** | **Schema:** | **User:** | **Password:** |
|-----------------|---------------|-------------|-----------|---------------|
| wpdbDS          | WP85DB        | FDBKDB      | db2run1   | passw0rd      |
| wpdbDS          | WP85DB        | LMDB        | db2run1   | passw0rd      |
| wpdbDS          | WP85DB        | RELDB       | db2run1   | passw0rd      |
| wpdbDS          | WP85DB        | COMMDB      | db2run1   | passw0rd      |
| wpdbDS          | WP85DB        | CUSTDB      | db2run1   | passw0rd      |
| wpdbDS          | WP85DB        | JCRDB       | db2run1   | passw0rd      |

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

| **URL:**                    | http://wp85-1.example.com:9060/admin |
|-----------------------------|--------------------------------------|
| **User account repository** | Federated repository                 |
| **Cell name:**              | wp85-1Cell01                         |

### Clusters

**Name: PortalCluster**

wp85-1Node01/WebSphere_Portal

wp85-2Node01/WebSphere_Portal

### Nodes and servers

| **Server**         | **Node**            | **WAS Server**   |
|--------------------|---------------------|------------------|
| wp85-1.example.com | wp85-1CellManager01 | dmgr             |
| wp85-1.example.com | wp85-1Node01        | nodeagent        |
| wp85-1.example.com | wp85-1Node01        | WebSphere_Portal |
| wp85-2.example.com | wp85-2Node01        | nodeagent        |
| wp85-2.example.com | wp85-2Node01        | WebSphere_Portal |

### Server configurations

#### wp85-1CellManager01/dmgr

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### wp85-1Node01/nodeagent

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### wp85-1Node01/WebSphere_Portal

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### wp85-2Node01/nodeagent

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### wp85-2Node01/WebSphere_Portal

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

### Server listening ports

#### wp85-1CellManager01/dmgr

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

#### wp85-1Node01/nodeagent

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

#### wp85-1Node01/WebSphere_Portal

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

#### wp85-2Node01/nodeagent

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

#### wp85-2Node01/WebSphere_Portal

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

| **User account DN:** | cn=krb_wp85,ou=Service Accounts,dc=example,dc=lan |
|----|----|
| **User account password:** | passw0rd |
| **Dynamically update SPNEGO:** | true |
| **Enable SPNEGO:** | true |
| **Allow fall back to application authentication mechanism:** | true |
| **Keytab file:** | /opt/IBM/WebSphere/spnego/krb_wp85.keytab |
| **Kerberos configuration file:** | /opt/IBM/WebSphere/spnego/krb5.conf |
| **Service principal name:** | HTTP/wp85.example.com@EXAMPLE.LAN |
| **Kerberos realm name:** | EXAMPLE.LAN |
| **Filter criteria:** | request-url!=/seedlist/authverify;request-url!=/seedlist/server;request-url!=/seedlist/myserver;request-url!=noSPNEGO |
| **Filter class:** |  |
| **SPNEGO not supported error page URL:** | http://wp85.example.com/TAIRedirect.html |
| **NTLM token received error page URL:** | http://wp85.example.com/TAIRedirect.html |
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
| LOG_ROOT | /var/log/was/\${WAS_CELL_NAME} | Node=wp85-1CellManager01 |
| LOG_ROOT | /var/log/was/\${WAS_CELL_NAME} | Node=wp85-2Node01 |
| LOG_ROOT | /var/log/was/\${WAS_CELL_NAME} | Node=wp85-1Node01 |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=wp85-1CellManager01,Server=dmgr |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=wp85ihs-2UnmanagedNode,Server=webserver1 |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=wp85-2Node01,Server=WebSphere_Portal |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=wp85-1Node01,Server=WebSphere_Portal |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=wp85ihs-1UnmanagedNode,Server=webserver1 |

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

### wp85ihs-1.dmz.example.com

| **Database:** | /opt/IBM/HTTPServer/conf/wp85ihs-1.dmz.example.com.kdb |
|---------------|--------------------------------------------------------|
| **Password:** | passw0rd                                               |

### wp85ihs-2.dmz.example.com

| **Database:** | /opt/IBM/HTTPServer/conf/wp85ihs-2.dmz.example.com.kdb |
|---------------|--------------------------------------------------------|
| **Password:** | passw0rd                                               |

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

**Server: wp85-1 wp85-2**

Remove 127.0.0.2 reference from local hosts file

```
sed -i 's/^127\.0\.0\.2/#127.0.0.2/g' /etc/hosts
```

**Server: wp85-1 wp85-2**

Mount NFS share with installation files to server.

```
mkdir -p /net/
mount 
```

**Server: wp85-1 wp85-2**

Increase “number of files open” limit:

```
cat >> /etc/security/limits.conf << EOT
root             soft   nofile           20000
root             hard   nofile           20000
EOT

logout
```

And log in again

**Server: wp85-1 wp85-2 wp85ihs-1 wp85ihs-2 edge85-1 edge85-2**

Use BASH!

```
bash
```

**Server: wp85-1 wp85-2**

If using WPARs, then ensure that WAS can install on AIX with WPAR:

```
export JAVA_COMPILER=NONE
```

**Server: wp85-1 wp85-2 wp85ihs-1 wp85ihs-2 edge85-1 edge85-2**

Setup an alias for l

```
alias l='ls -aFl'
```

### Installing IBM Installation Manager

**Server: wp85-1 wp85-2 wp85ihs-1 wp85ihs-2 edge85-1 edge85-2**

```
/net/files/srv/install/wp/8500/SETUP/IIM/linux_x86_64/installc\
 -acceptLicense\
 -log /tmp/install-im1710-log.xml\
 -showVerboseProgress
```

**Server: wp85-1 wp85-2 wp85ihs-1 wp85ihs-2 edge85-1 edge85-2**

#### Add imcl to PATH

```
cat > /etc/profile.d/imcl_path.sh << EOF
#!/bin/sh
test \$UID -lt 100 && PATH=\${PATH}:/opt/IBM/InstallationManager/eclipse/tools
export PATH
EOF
. /etc/profile.d/imcl_path.sh
```

**Server: wp85-1 wp85-2 wp85ihs-1 wp85ihs-2 edge85-1 edge85-2**

#### Add imcl bash completion

```
wget -O /etc/bash_completion.d/imcl "https://raw.githubusercontent.com/atterdag/bash-completion-imcl/master/imcl"
. /etc/bash_completion.d/imcl
```

## Installing WebSphere Portal prerequisite software

### Installing WebSphere Application Server 8.5.5 Fixpack 2

You can of course install the WAS, and SDK as a part of the Portal installation. You just have to extract all the images from the WP eAssembly into the same directory, and install the SETUP repository, and it will install all required repositories. However I want to break down the installation to show what components are required.

Furthermore this way you can actually install the latest WAS FP version before installing WP, but I'll show how to update WAS etc later in the guide.

#### Installing IBM WebSphere Application Server 8.5.5.2

**Server: wp85-1 wp85-2**

```
imcl install com.ibm.websphere.ND.v85\
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/AppServer\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -installFixes none\
 -log /tmp/install-was8552-log.xml\
 -nl en\
 -record /tmp/install-was8552-response.xml\
 -repositories /net/files/srv/install/wp/8500/WAS8552\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

#### Installing IBM WebSphere SDK Java 7.0.6.1

Just to make it interesting for us, IBM decided to use a different versioning standard than the other WAS components (8.5.5.0, 8.5.5.1 etc)

**Server: wp85-1 wp85-2**

```
imcl install com.ibm.websphere.IBMJAVA.v70\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -installFixes none\
 -log /tmp/install-ibmjava7061-log.xml\
 -nl en\
 -record /tmp/install-ibmjava7061-response.xml\
 -repositories /net/files/srv/install/wp/8500/IBMJAVA7\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

#### Install additional ifixes for WAS 8.5.5.2

Both iFixes have been included in fix pack 3 (ref http://www-01.ibm.com/support/docview.wss?uid=swg27036319), so unless you decide to *stay* on WAS 8.5.5.2, then you don't have to install these.

**Server: wp85-1, wp85-2**

```
imcl install 8.5.5.0-WS-WASProd-IFPI15756\
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/AppServer\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -log /tmp/install-was8552-IFPI15756-log.xml\
 -nl en\
 -record /tmp/install-was8552-IFPI15756-response.xml\
 -repositories /net/files/srv/install/wp/8500/SETUP\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

**Server: wp85-1, wp85-2**

```
imcl install 8.5.5.2-WS-WAS-IFPI15581\
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/AppServer\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -log /tmp/install-was8552-IFPI15756-log.xml\
 -nl en\
 -record /tmp/install-was8552-IFPI15756-response.xml\
 -repositories /net/files/srv/install/wp/8500/SETUP\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

### Installing DB2 Runtime Client 10.5.0.5

**Server: wp85-1 wp85-2**

```
/net/files/srv/install/db2wse/10503/linux64/server_r/db2_install -b /opt/ibm/db2/V10.5 -p RTCL && \
/net/files/srv/install/db2fps/10505/linux64/universal/installFixPack -b /opt/ibm/db2/V10.5 -n
```

## Base installation and configuration of primary WebSphere Portal node

### Installing WebSphere Portal 8.5.0.0

**Server: wp85-1**

#### Install WebSphere Portal Server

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
 -repositories /net/files/srv/install/wp/8500/WP85_Server\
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
user.wp.hostname,,com.ibm.websphere.PORTAL.SERVER.v85=wp85-1.example.com,\
user.wp.cellname,,com.ibm.websphere.PORTAL.SERVER.v85=wp85-1Node01,\
user.wp.nodename,,com.ibm.websphere.PORTAL.SERVER.v85=wp85-1Node01,\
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

**Server: wp85-1**

#### Install WebSphere Portal Enable license \*optional\*

If you need to use either the WCM rendering portlets, or the WCM authoring portlet, then you need to acquire a Portal Enable license, and then install it.

Kill the WebSphere_Portal server:

```
/opt/IBM/WebSphere/wp_profile/bin/stopServer.sh WebSphere_Portal -username wpsadmin_local -password passw0rd
```

Install license

```
imcl install com.ibm.websphere.PORTAL.ENABLE.v85,enable.upsell\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -eclipseLocation /opt/IBM/WebSphere/PortalServer\
 -installFixes none\
 -log /tmp/install-wp8500-enable-log.xml\
 -nl en\
 -record /tmp/install-wp8500-enable-response.xml\
 -repositories /net/files/srv/install/wp/8500/WP85_Enable\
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

**Server: wp85-1**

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

**Server: wp85-1**

Kill the WebSphere_Portal server:

```
/opt/IBM/WebSphere/wp_profile/bin/stopServer.sh WebSphere_Portal -username wpsadmin_local -password passw0rd
/opt/IBM/WebSphere/AppServer/profiles/cw_profile/bin/stopServer.sh server1 -username cwadmin -password passw0rd
```

**Server: wp85-1**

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

**Server: wp85-1**

Completing the CF04 installation

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh PRE-APPLY-FIX && \
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh APPLY-FIX -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd && \
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh action-update-wcm-extensions -DWasPassword=passw0rd-DPortalAdminPwd=passw0rd
```

### Create a milestone backup

**Server: wp85-1**

```
/opt/IBM/WebSphere/wp_profile/bin/stopServer.sh WebSphere_Portal -username wpsadmin_local -password passw0rd
```

**Server: wp85-1**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/00_portal_installed_and_updated_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
```

### Configure database

**Server: wp85-1**

#### Backup the configuration files

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh  -DWasPassword=passw0rd backup-property-files-for-dbxfer -DWasPassword="passw0rd"
```

**Server: db2**

#### Create DB2 users, and group

Define DB group, and user names in variables (its just easier than search'n'replace)

```
export HISTCONTROL=ignoreboth

export db2_instance=db2inst1
export dba_ID=db2adm1
 export dba_pwd=passw0rd
export configID=db2usr1
 export config_pwd=passw0rd
export run_ID=db2run1
 export run_pwd=passw0rd

export base_config_group=wp_base_config_users
export jcr_config_group=wp_jcr_config_users
export pzn_config_group=wp_pzn_config_users

export base_runtime_group=wp_base_runtime_users
export jcr_runtime_group=wp_jcr_runtime_users
export pzn_runtime_group=wp_pzn_runtime_users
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
su - $db2_instance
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

export base_config_group=wp_base_config_users
export jcr_config_group=wp_jcr_config_users
export pzn_config_group=wp_pzn_config_users

export base_runtime_group=wp_base_runtime_users
export jcr_runtime_group=wp_jcr_runtime_users
export pzn_runtime_group=wp_pzn_runtime_users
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
export dbname=WP85DB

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

db2 "CONNECT TO $WPJCR"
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

**Server: wp85-1**

#### Copy DB JCR collation files from Portal Server to DB server

```
scp /opt/IBM/WebSphere/PortalServer/jcr/wp.content.repository.install/lib/wp.content.repository.install.jar db2.example.com:/tmp && \
scp /opt/IBM/WebSphere/wp_profile/PortalServer/jcr/config/registerCollationUDFTemplate.sql db2.example.com:/tmp
```

**Server: db2**

#### Configure JCR collation on DB server

```
su - $db2_instance 
```

NB: Either "WP85DB" or "WPJCR" depending if using a single or multiple DBs

```
export jcrdbname=WP85DB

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
db2start && \
db2 CONNECT TO $jcrdbname USER $dba_ID USING $dba_pwd && \ 
db2 "values jcr.sortkeyj('abc','en')" && \
db2 "DISCONNECT $jcrdbname" && \
db2 "TERMINATE"
```

**Server: wp85-1**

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
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/wp_profile/bin/wsadmin.sh -lang jython -username wpsadmin_local -password passw0rd -f /tmp/enable_jcr_collation.py
```

**Server: wp85-1**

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
export dbname=WP85DB

for dbdomain in {feedback,likeminds,release,community,customization,jcr}; do
 case $dbdomain in
  release|community|community)
   DbConfigRoleName=WP_BASE_CONFIG_USERS
   DbRuntimeRoleName=WP_BASE_RUNTIME_USERS
   ;;
  jcr)
   DbConfigRoleName=WP_JCR_CONFIG_USERS
   DbRuntimeRoleName=WP_JCR_RUNTIME_USERS
   ;;
  feedback|likeminds)
   DbConfigRoleName=WP_PZN_CONFIG_USERS
   DbRuntimeRoleName=WP_PZN_RUNTIME_USERS
   ;;
 esac
 echo "${dbdomain}.DbType=db2" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbUser=$configID" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbPassword=$config_pwd" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbRuntimeUser=$run_ID" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbRuntimePassword=$run_pwd" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DBA.DbUser=$dba_ID" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DBA.DbPassword=$dba_pwd" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbConfigRoleName=$DbConfigRoleName" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbRuntimeRoleName=$DbRuntimeRoleName" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbSchema=$dbdomain" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
done
```

##### If using the same database for all DB domains - Define DB connection properties

```
export dbname=WP85DB

for dbdomain in {feedback,likeminds,release,community,customization,jcr}; do
 echo "${dbdomain}.DbType=db2" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbName=$dbname" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
 echo "${dbdomain}.DbUrl=jdbc:db2://db2.example.com:50001/$dbname:returnAlias=0;" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
done
```

##### If using individual database for each DB domain - Define DB connection properties

```
WPREL=WPREL
WPCOMM=WPCOMM
WPCUST=WPCUST
WPJCR=WPJCR
WPFDBK=WPFDBK
WPLM=WPLM

for dbdomain in {feedback,likeminds,release,community,customization,jcr}; do
 case "$dbdomain" in
  feedback)
   dbname=$WPFDBK
   dsname=wpfdbkdbDS
   ;;
  likeminds)
   dbname=$WPLM
   dsname=wplmdbDS
   ;;
  release)
   dbname=$WPREL
   dsname=wpreldbDS
   ;;
  community)
   dbname=$WPCOMM
   dsname=wpcommdbDS
   ;;
  customization)
   dbname=$WPCUST
   dsname=wpcustdbDS
   ;;
  jcr)
   dbname=$WPJCR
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

**Server: wp85-1**

#### Validate database connection properties

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" validate-database validate-database-environment
```

**Server: wp85-1**

#### Stop Portal

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" stop-portal-server
```

**Server: wp85-1**

#### Transfer database to DB2

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"   -DTransferDomainList=feedback,likeminds,release,community,customization,jcr database-transfer enable-profiles-check-managed package-profiles
```

**Server: wp85-1**

#### Automatically apply GRANTs to DB(s)

You can also grant privileges manually, but this is only recommended if your DBA won't give out the db2adm1 credentials.

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" grant-runtime-db-user-privileges
```

**Server: db2**

#### Manually apply GRANTs to DB(s)

```
export dba_ID=db2adm1
su - $dba_ID
```

##### If using a single database

```
WPREL=WP85DB
WPCOMM=WP85DB
WPCUST=WP85DB
WPJCR=WP85DB
WPFDBK=WP85DB
WPLM=WP85DB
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

**Server: wp85-1**

#### Configure the JCR domain to support large files

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh datasource-enable-fully-materialize-lob-data
```

### Create a milestone backup

**Server: wp85-1**

```
/opt/IBM/WebSphere/wp_profile/bin/stopServer.sh WebSphere_Portal -username wpsadmin_local -password passw0rd
```

**Server: wp85-1**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/01_database_transferred_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
```

### Configure Cluster

**Server: wp85-1**

#### Start WebSphere_Portal

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh start-portal-server
```

**Server: wp85-1**

#### Creating and augmenting a Deployment Manager

In contrast to the WebSphere_Portal, and nodeagent servers, its complex to change the dmgr ports afterwards using the console. So please come to a decision first whether you want the dmgr to use the default ports, specifying a starting port, and let PMR use the ports from that starting port, or use a specific set of ports:

##### Using default ports

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management -hostName wp85-1.example.com -profileName Dmgr01 -profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -cellName wp85-1Cell01 -nodeName wp85-1CellManager01 -enableAdminSecurity true -adminUserName wpsadmin_local -adminPassword passw0rd -defaultPorts
```

##### Using a starting port

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management -hostName wp85-1.example.com -profileName Dmgr01 -profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -cellName wp85-1Cell01 -nodeName wp85-1CellManager01 -enableAdminSecurity true -adminUserName wpsadmin_local -adminPassword passw0rd -startingPort 20000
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
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management -hostName wp85-1.example.com -profileName Dmgr01 -profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -cellName wp85-1Cell01 -nodeName wp85-1CellManager01 -enableAdminSecurity true -adminUserName wpsadmin_local -adminPassword passw0rd -portsFile /tmp/dmgr_ports.props
```

**Server: wp85-1**

#### Augmenting the deployment manager

```
cd /opt/IBM/WebSphere/AppServer
unzip -o /opt/IBM/WebSphere/PortalServer/filesForDmgr/filesForDmgr.zip
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -augment -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management.portal.augment -profileName Dmgr01
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
```

**Server: wp85-1**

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
print "*** saving configuration ***"
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wpsadmin_local -password passw0rd -f /tmp/post_create_dmgr.py
```

**Server: wp85-1**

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

**Server: wp85-1**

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
print '*** saving configuration ***' 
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

**Server: wp85-1**

#### Restart deployment manager

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wpsadmin_local -password passw0rd
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
```

**Server: wp85-1**

#### Create Cluster

Federate node

```
echo "PrimaryNode=true" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
echo "WasRemoteHostName=wp85-1.example.com" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

NB: If you’re not using the standard ports, then you need to change to the SOAP port that the deployment manager is listening.

```
echo "WasSoapPort=8879" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties

/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" -DDmgrNodeName=wp85-1CellManager01 -DDmgrCellName=wp85-1Cell01 -DdmgrProfilePath=/opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -DisRemoteDmgr=true add-node
```

If you don't want to use the default ports for the node agent, then run the` addNode.sh` command directly with `-startingport <portnumber>`, or `-portprops <qualified-filename>` similar to when you created the deployment manager. Fx:

```
/opt/IBM/WebSphere/wp_profile/bin/addNode.sh wp85-1.example.com -includeapps -includebuses -username wpsadmin_local -password passw0rd -startingport 30000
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

**Server: wp85-1**

#### Stop servers

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wpsadmin_local -password passw0rd -stopservers && \
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wpsadmin_local -password passw0rd
```

### Create a milestone backup

**Server: wp85-1**

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wpsadmin_local -password passw0rd -stopservers
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wpsadmin_local -password passw0rd
```

**Server: wp85-1**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/02_cluster_created_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
```

### Enable federated security (LDAP)

**Server: wp85-1**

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

**Server: wp85-1**

#### Start deployment manager, and nodeagent

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
/opt/IBM/WebSphere/wp_profile/bin/startNode.sh
```

**Server: wp85-1**

#### Adding LDAP server to WAS cell’s federated repository (VMM)

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" validate-federated-ldap && \
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" wp-create-ldap recycle-dmgr-if-cluster
```

**Server: wp85-1**

#### Ensure that connection pool is disabled, and set LDAP server timeout

```
cat > /tmp/configureVmmLDAP.py << EOF
ldapHostName = 'ldap.example.com'
ldapPort = '636'
ldapTimeout = '30'
ldapConnectionPool = 'false'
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

**Server: wp85-1**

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

**Server: wp85-1**

#### Reregister scheduled tasks administrator

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" stop-portal-server start-portal-server reregister-scheduler-tasks
```

**Server: wp85-1**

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

**Server: wp85-1**

#### Changing WebSphere Portal administrator to a user from LDAP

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

**Server: wp85-1**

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

**Server: wp85-1**

#### Update search administrator

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" start-portal-server action-fixup-after-security-change-portal-wp.search.webscanner
```

Restart all servers

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" recycle-servers-after-security-change start-portal-server
```

**Server: wp85-1**

#### Validate federated LDAP attributes

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh wp-validate-federated-ldap-attribute-config
```

**Server: wp85-1**

#### Run the member fixer tool

```
echo "uid=wpsadmin_local,o=defaultWIMFileBasedRealm -> uid=wpsadmin,ou=users,o=example" >> /opt/IBM/WebSphere/wp_profile/PortalServer/wcm/shared/app/config/wcmservices/MemberFixerModule.properties

/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" -DallLibraries=true -Dfix=true -DaltDn=update -DmismatchedId=update -DinvalidDn=update -DnoRealmDn=true run-wcm-admin-task-member-fixer
```

Restart WebSphere Portal Server

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" stop-portal-server start-portal-server
```

**Server: wp85-1**

#### Mapping LDAP attributes to WAS VMM attributes

Add attribute mapping to wkplc

```
echo "federated.ldap.attributes.mapping.ldapName=uid,cn,sn,preferredLanguage,displayName,initials,mail,mail,jpegPhoto,labeledURI,carLicense,telephoneNumber,facsimileTelephoneNumber,pager,mobile,homePostalAddress,postalAddress,roomNumber,l,l,st,st,street,postalCode,city,employeeType,employeeNumber,manager,secretary,departmentNumber,title,title,c,c,givenName,homePostalAddress,postalAddress,description,businessCategory,seeAlso,ibm-kn" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
echo "federated.ldap.attributes.mapping.portalName=uid,cn,sn,preferredLanguage,displayName,initials,mail,ibm-primaryEmail,jpegPhoto,labeledURI,carLicense,telephoneNumber,facsimileTelephoneNumber,pager,mobile,homePostalAddress,postalAddress,roomNumber,l,localityName,st,stateOrProvinceName,street,postalCode,city,employeeType,employeeNumber,manager,secretary,departmentNumber,title,ibm-jobTitle,c,countryName,givenName,homeAddress,businessAddress,description,businessCategory,seeAlso,kerberosId" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

Creating the mapping

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" wp-validate-federated-ldap-attribute-config && \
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

**Server: wp85-1**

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

print '******* saving configuration *******'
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

**Server: wp85-1**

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

print '******* saving configuration *******'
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

**Server: wp85-1**

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
```

**Server: wp85-1**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/03_ldap_configured_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
```

## Base installation, and configuration of additional WebSphere Portal node

### Installing WebSphere Portal 8.5.0.0

**Server: wp85-2**

#### Install WebSphere Portal Server

```
PORTAL_PASSWORD=$(imcl encryptString passw0rd)

imcl install com.ibm.websphere.PORTAL.SERVER.v85,ce.install,portal.binary\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -eclipseLocation /opt/IBM/WebSphere/PortalServer\
 -installFixes none\
 -log /tmp/install-wp8500-log.xml\
 -nl en\
 -record /tmp/install-wp8500-response.xml\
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
user.cw.userid,,com.ibm.websphere.PORTAL.SERVER.v85=cwadmin,\
user.cw.password,,com.ibm.websphere.PORTAL.SERVER.v85=${PORTAL_PASSWORD},\
user.iim.currentlocale,,com.ibm.websphere.PORTAL.SERVER.v85=en,\
user.wp.base.offering,,com.ibm.websphere.PORTAL.SERVER.v85=portal.server\
 -showVerboseProgress
```

**Server: wp85-2**

#### Install WebSphere Portal Enable features \*optional\*

```
imcl install com.ibm.websphere.PORTAL.ENABLE.v85,enable.upsell\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -eclipseLocation /opt/IBM/WebSphere/PortalServer\
 -installFixes none\
 -log /tmp/install-wp8500-enable-log.xml\
 -nl en\
 -record /tmp/install-wp8500-enable-response.xml\
 -repositories /net/files/srv/install/wp/8500/WP85_Enable\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

### Installing WebSphere Portal 8.5.0.0 CF04

**Server: wp85-2**

Kill the configuration wizard server:

```
/opt/IBM/WebSphere/AppServer/profiles/cw_profile/bin/stopServer.sh server1  -username cwadmin -password passw0rd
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

**Server: wp85-2**

Ensure that additional WebSphere Portal nodes have their WP profiles updated automatically

```
cat >> /opt/IBM/WebSphere/PortalServer/wps.properties << EOT
ProfileName=wp_profile
ProfileDirectory=/opt/IBM/WebSphere/wp_profile
EOT
```

### Create additional WebSphere Portal node profile

**Server: wp85-2**

#### Copy profileTemplate from wp85-1

```
mkdir /opt/IBM/WebSphere/PortalServer/profileTemplates
scp wp85-1:/opt/IBM/WebSphere/PortalServer/profileTemplates/profileTemplates.zip /opt/IBM/WebSphere/PortalServer/profileTemplates/
```

**Server: wp85-2**

#### Install WebSphere Portal profile template

```
(cd /opt/IBM/WebSphere/PortalServer/profileTemplates && \
unzip -o profileTemplates.zip && \
chmod -R 755 /opt/IBM/WebSphere/PortalServer/profileTemplates && \
./installPortalTemplates.sh /opt/IBM/WebSphere/AppServer)
```

**Server: wp85-2**

#### Create wp_profile

##### Using default ports

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/PortalServer/profileTemplates/managed.portal -profileName wp_profile -profilePath /opt/IBM/WebSphere/wp_profile -cellName wp85-2Node01 -nodeName wp85-2Node01 -hostName wp85-2.example.com -defaultPorts
```

##### Using a starting port

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/PortalServer/profileTemplates/managed.portal -profileName wp_profile -profilePath /opt/IBM/WebSphere/wp_profile -cellName wp85-2Node01 -nodeName wp85-2Node01 -hostName wp85-2.example.com -startingPort 10000
```

##### Using a ports file

The ports below are the same as the primary node, so use this option if your IHS'es are going to be in a DMZ, as it will make the firewall rules easier.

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
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/PortalServer/profileTemplates/managed.portal -profileName wp_profile -profilePath /opt/IBM/WebSphere/wp_profile -cellName wp85-2Node01 -nodeName wp85-2Node01 -hostName wp85-2.example.com -portsFile /tmp/WebSphere_Portal_ports.props
```

**Server: wp85-2**

#### Check node can connect to database

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh validate-database
```

**Server: wp85-2**

#### Federate node

```
cat > /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties << EOF
PrimaryNode=false
WasRemoteHostName=wp85-1.example.com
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
/opt/IBM/WebSphere/wp_profile/bin/addNode.sh wp85-1.example.com -includeapps -includebuses -username wasadmin -password passw0rd -startingport 30000
```

**Server: wp85-2**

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

**Server: wp85-1, wp85-2**

Stop node agent and servers:

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
```

**Server: wp85-1**

Stop deployment manager:

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
```

**Server: wp85-1, wp85-2**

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

**Server: wp85-1 wp85-2**

Of course you can also define which ports you want to use while installing WebSphere Portal, and federating profile:

When installing WebSphere Portal you can only define an alternative starting port, but not specific ports. To change the starting ports for WebSphere_Portal change this line in the -properties,

```
user.wp.portal.port,,com.ibm.websphere.PORTAL.SERVER.v85=30000
```

When federating the profile you can either set a starting port, or set specific ports using addnode with either

```
/opt/IBM/WebSphere/wp_profile/bin/addNode.sh wp85-1.example.com -includeapps -includebuses -username wpsadmin_local -password passw0rd -startingport 30000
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
/opt/IBM/WebSphere/wp_profile/bin/addNode.sh wp85-1.example.com -includeapps -includebuses -username wasadmin -password passw0rd -portprops /tmp/nodeagent_ports.props
```

### Changing ports after installation:

**Server: wp85-1 wp85-2**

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

**Server: wp85-1**

This is a bit dodgy, and can break your DMGR, but it's supposed to work.

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
cat > /tmp/change_ports_dmgr.py << EOF
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName CELL_DISCOVERY_ADDRESS -host wp85-1.example.com -port 20009 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName BOOTSTRAP_ADDRESS -host wp85-1.example.com -port 20002 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName IPC_CONNECTOR_ADDRESS -host wp85-1.example.com -port 20004 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName SOAP_CONNECTOR_ADDRESS -host wp85-1.example.com -port 20003 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName ORB_LISTENER_ADDRESS -host wp85-1.example.com -port 20008 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName SAS_SSL_SERVERAUTH_LISTENER_ADDRESS -host wp85-1.example.com -port 20005 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS -host wp85-1.example.com -port 20007 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS -host wp85-1.example.com -port 20006 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName WC_adminhost -host wp85-1.example.com -port 20000 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName WC_adminhost_secure -host wp85-1.example.com -port 20001 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName DCS_UNICAST_ADDRESS -host wp85-1.example.com -port 20010 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName XDAGENT_PORT -host wp85-1.example.com -port 20020 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName OVERLAY_UDP_LISTENER_ADDRESS -host wp85-1.example.com -port 20021 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName OVERLAY_TCP_LISTENER_ADDRESS -host wp85-1.example.com -port 20022 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName DataPowerMgr_inbound_secure -host wp85-1.example.com -port 20011 -modifyShared true]')
result = AdminTask.modifyServerPort('dmgr', '[-nodeName wp85-1CellManager01 -endPointName STATUS_LISTENER_ADDRESS -host wp85-1.example.com -port 20023 -modifyShared true]')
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

**Server: wp85ihs-1 wp85ihs-2**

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

**Server: wp85ihs-1 wp85ihs-2**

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

**Server: wp85ihs-1 wp85ihs-2**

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

**Server: wp85ihs-1 wp85ihs-2**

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
wasMachineHostname=wp85-1.example.com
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

**Server: wp85ihs-1 wp85ihs-2**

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
    ServerName $HOSTNAME.dmz.example.com
    #DocumentRoot htdocs
    
    # Enable SSL for this VirtualHost - duh!
    SSLEnable

    # Use the FIPS 140-2 validated cryptographic modules and ciphers 
    # available in the bundled GSKit library.
    SSLFIPSEnable

    # Only allow TLSv1.2
    SSLProtocolEnable TLSv12

    # And disable all other SSL protocols
    SSLProtocolDisable SSLv2 SSLv3 TLSv1 TLSv11

    # Only allow TLSv12 ciphers
    SSLCipherSpec TLSv12

  </VirtualHost>
  # Disable all SSL from here on
  SSLDisable

  # Define the server configuration default certificate
  SSLServerCert $HOSTNAME.dmz.example.com

  # Server configuration default keystore
  Keyfile "/opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb"

  # Default keystore stash file
  SSLStashFile "/opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.sth"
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
  RewriteRule /(.*)/ibm_security_logout(.*) //ibm_security_logout?logoutExitPage=http://$HOSTNAME.dmz.example.com/ihs-index.html [noescape,L,R]
</IfModule>
EOF
echo "Include conf/httpd.conf.include" >> /opt/IBM/HTTPServer/conf/httpd.conf
```

**Server: wp85ihs-1 wp85ihs-2**

#### Create SSL keystores

Creating keystore, and import certificates from PKCS#12 keystores.

```
/opt/IBM/HTTPServer/bin/gskcmd -keydb -create -db /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -pw passw0rd -type cms -stash
/opt/IBM/HTTPServer/bin/gskcmd -cert -add -db /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -pw passw0rd -type cms -label example-ca -file /net/main/srv/common-setup/ssl/cacert.pem -format ascii -trust enable
/opt/IBM/HTTPServer/bin/gskcmd -cert -import -db /net/main/srv/common-setup/ssl/$HOSTNAME.dmz.example.com-cert.p12 -target /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -pw passw0rd -target_pw passw0rd -type pkcs12 -label $HOSTNAME.dmz.example.com -target_type cms
/opt/IBM/HTTPServer/bin/gskcmd -cert -setdefault -db /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -label $HOSTNAME.dmz.example.com -pw passw0rd -type cms
```

List certificates in keystore

```
/opt/IBM/HTTPServer/bin/gskcmd -cert -list -db /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -pw passw0rd -type cms
```

When having to update a renewed certificate in a year:

```
/opt/IBM/HTTPServer/bin/gskcmd -cert -receive -db /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -file "/net/main/srv/common-setup/ssl/$HOSTNAME.dmz.example.com-cert.pem" -pw passw0rd -type kdb -format ascii -default_cert yes
```

**Server: wp85ihs-1 wp85ihs-2**

#### Create custom 500 status page

```
APPLICATION="IBM WebSphere Portal"

cat > /opt/IBM/HTTPServer/htdocs/500.html << EOF
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd"><html>    <head> <title>$APPLICATION is currently unavailable</title>    </head>    <body> <p><i>Dear User</i></p>        <p><b>Right now $APPLICATION is shutdown.</b></p> <p>This may be because $APPLICATION has been taken down for maintenance purposes or because we are experiencing an error with $APPLICATION at the moment.</p>        <p><em>We are very sorry for the inconvenience, and we do hope $APPLICATION will be up again soon.</em></p>    </body></html>
EOF
```

**Server: wp85ihs-1 wp85ihs-2**

#### Change document root page to redirect to WebSphere Portal

```
mv /opt/IBM/HTTPServer/htdocs/index.html /opt/IBM/HTTPServer/htdocs/ihs-index.html

APPLICATION="IBM WebSphere Portal"

cat > /opt/IBM/HTTPServer/htdocs/index.html << EOF
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd"><html>    <head> <title>Redirecting to $APPLICATION</title> <meta http-equiv="REFRESH" content="0;URL=/wps/myportal">    </head>    <body> <script type="text/javascript">     window.opener = null; </script>    </body></html>
EOF
```

**Server: wp85ihs-1 wp85ihs-2**

#### Set up a nice favicon

`wget -O /opt/IBM/HTTPServer/htdocs/favicon.ico `[`http://www.ibm.com/favicon.ico`](http://www.ibm.com/favicon.ico) 

**Server: wp85ihs-1 wp85ihs-2**

#### Restarting IHS

```
/opt/IBM/HTTPServer/bin/apachectl restart
/opt/IBM/HTTPServer/bin/adminctl restart
```

### Adding IHS to WAS Cell

**Server: wp85-1**

#### Registering IHS

```
WEBSERVER_PREFIX="wp85ihs"
for i in {1,2}; do
  cat > /tmp/create-${WEBSERVER_PREFIX}-${i}-webserver.py << EOF
result = AdminTask.createUnmanagedNode('[-nodeName ${WEBSERVER_PREFIX}-${i}UnmanagedNode -hostName ${WEBSERVER_PREFIX}-${i}.dmz.example.com -nodeOperatingSystem linux]')
AdminTask.createWebServer('${WEBSERVER_PREFIX}-${i}UnmanagedNode', '[-name webserver1 -templateName IHS -serverConfig [-webPort 80 -serviceName -webInstallRoot /opt/IBM/HTTPServer -webProtocol HTTP -configurationFile -errorLogfile -accessLogfile -pluginInstallRoot /opt/IBM/WebSphere/Plugins -webAppMapping ALL] -remoteServerConfig [-adminPort 8008 -adminUserID ihsadmin -adminPasswd passw0rd -adminProtocol HTTP]]') 
result = AdminConfig.save()
EOF
  /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/create-${WEBSERVER_PREFIX}-${i}-webserver.py
done
```

**Server: wp85-1**

#### WAS/WP, and IHS post configuration

```
WEBSERVER_PREFIX="wp85ihs"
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
    result = AdminConfig.modify(variableSubstitutionEntry, '[[value "${WEBSERVER_PREFIX}.dmz.example.com"]]')
    print "WCM_HOST has been set to ${WEBSERVER_PREFIX}.dmz.example.com"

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

result = AdminConfig.save()
EOF

/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/create-virtualhosts-and-ihs-servertimeout.py
```

### Create a milestone backup

**Server: wp85ihs-1 wp85ihs-2**

Stop IHS servers:

```
/opt/IBM/HTTPServer/bin/apachectl stop
/opt/IBM/HTTPServer/bin/adminctl stop
```

**Server: wp85-1 wp85-2**

Stop node agent, and WAS servers

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
```

**Server: wp85-1**

Stop deployment manager:

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
```

**Server: wp85ihs-1 wp85ihs-2**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/07_ihs_installed_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - Plugins/ | gzip -c > $TARGET/Plugins.tar.gz
tar cf - Toolbox/ | gzip -c > $TARGET/Toolbox.tar.gz
cd /opt/IBM/
tar cf - HTTPServer/ | gzip -c > $TARGET/HTTPServer.tar.gz
```

**Server: wp85-1 wp85-2**

```
export TARGET=/data/backup/websphere/milestones/$(hostname)/07_ihs_installed_milestone
mkdir -p $TARGET
cd /opt/IBM/WebSphere
tar cf - AppServer/ | gzip -c > $TARGET/AppServer.tar.gz
tar cf - PortalServer/ | gzip -c > $TARGET/PortalServer.tar.gz
tar cf - wp_profile/ | gzip -c > $TARGET/wp_profile.tar.gz
```

## Final configuration

### Tell WAS command line tools to use Java 1.7

**Server: wp85-1 wp85-2**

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

**Server: wp85-1, wp85-1**

#### Install unrestricted JCE policy files

Java 1.6

```
unzip -o -d /opt/IBM/WebSphere/AppServer/java/jre/lib/security/ /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

Java 1.7

```
unzip -o -d /opt/IBM/WebSphere/AppServer/java_1.7_64/jre/lib/security/  /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

**Server: wp85ihs-1, wp85ihs-2**

```
unzip -o -d /opt/IBM/HTTPServer/java/jre/lib/security/ /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

### Basic Performance Tuning

The default values for HEAP sizes, caching etc are applicable for a demonstration environment. Which is typically not sufficient for any other environment be it sandbox, development, test, pre-production and certainly production environments. So tuning is important for just about ANY installations, however tuning is individual for each deployment depending on what the deployment is for, and how it's used.

This means the following default tuning for environment will be so generic, that it won’t really do much good besides as a starting point, and additional performance testing, and tuning is required before going live with an environment. To gain a better understanding of what can be tuned in a WebSphere Portal Server deployment, then please refer to the [Tune your environment](http://www-01.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/mp/install/tune_servers.dita) chapter from the [IBM WebSphere Portal 8.5 Knowledge Center](http://www-01.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/welcome/wp_welcome.html), and the [IBM WebSphere Portal V 8.5 Performance Tuning Guide](https://www-10.lotus.com/ldd/portalwiki.nsf/dx/IBM_WebSphere_Portal_V_8.5_Performance_Tuning_Guide).

But to start with we just rung the new ConfigEngine task that sets the common initial tuning changes to the environment that IBM introduced with WebSphere Portal 8.5.

**Server: wp85-1, wp85-2**

#### Running initial portal performance tuning task

Preparing configuration files

```
cp -r \
/opt/IBM/WebSphere/PortalServer/installer/wp.config/config/TuningTask \
/opt/IBM/WebSphere/wp_profile/PortalServer/config
```

Running initial tuning on a WebSphere Portal Server (i.e. no WCM features)

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh \
tune-initial-portal-performance \
-DTuningPropertiesDirectory=/opt/IBM/WebSphere/wp_profile/PortalServer/config/TuningTask
```

Running the task with on an WCM rendering environment (i.e. a WebSphere Portal Enable, or WebSphere Portal Extend environment.)

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh \
tune-initial-portal-performance \
-DTuningPropertiesDirectory=/opt/IBM/WebSphere/wp_profile/PortalServer/config/TuningTask \
-DAuthoringServer=false \
-Ddeployment.subscriberOnly=true
```

However here are a few additional changes that I normally recommend.

**Server: wp85-1**

#### Increase size of WebSphere Plugin ESI Cache

```
cat > /tmp/set_esi_cache_size.py << EOF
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

print 'saving configuration'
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
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/set_esi_cache_size.py
```

**Server: wp85-1**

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

**Server: wp85-1**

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

**Server: wp85-1**

#### Increase NA, DMGR HEAP size

The default HEAP sizes for the nodeagents, and dmgr JVMs properly isn't sufficient for larger portals that has to handle large deployment packages. So here's how to increase it

```
cat > /tmp/increase_na_and_dmgr_heap.py << EOF
dmgrHeapSizeMax='1024'
dmgrHeapSizeMin='300'
naHeapSizeMax='1024'
naHeapSizeMin='300'

def setJavaVirtualMachineProperty(server, property):
  print 'setting JVM property on ' + server
  javaVirtualMachine = AdminConfig.list('JavaVirtualMachine', server)
  AdminConfig.modify(javaVirtualMachine, property)

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  dmgrs = AdminTask.listServers('[-serverType DEPLOYMENT_MANAGER -nodeName ' + nodeName + ']').splitlines()
  for dmgr in dmgrs:
    setJavaVirtualMachineProperty(dmgr, [['initialHeapSize', dmgrHeapSizeMin], ['maximumHeapSize', dmgrHeapSizeMax], ['verboseModeGarbageCollection', 'false']])
  nodeagents = AdminTask.listServers('[-serverType NODE_AGENT -nodeName ' + nodeName + ']').splitlines()
  for nodeagent in nodeagents:
    setJavaVirtualMachineProperty(nodeagent, [['initialHeapSize', naHeapSizeMin], ['maximumHeapSize', naHeapSizeMax], ['verboseModeGarbageCollection', 'false']])
print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/increase_na_and_dmgr_heap.py
```

### Enable cross cluster PUMA cache invalidation

The default behavior of Portal is not to invalidate the PUMA cache across the cluster. But then if you change group memberships, or attributes for a user, then those changes will only exist on the cluster node the user was changed on. So tell PUMA to invalidate the cache across the cluster run the following resource environment provider custom properties.

**Server: wp85-1**

```
cat > /tmp/enable_puma_cache_invalidation.py << EOF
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
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP PumaStoreService/', 'store.puma_default.wim.cacheinvalidation.enabled', 'true')
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/enable_puma_cache_invalidation.py
```

### Search Engine Optimization (SEO)

Although this task is categorized as a SEO optimization task, but I equally regard it as a security hardening task, as it's about hiding to an internet audience that your platform is Portal. Obviously it's not all that needs to be done in this regard, but it's a good start to remove the immediate identifiers such as the /wps/portal, navigational state from the URL.

The following scripts will remove the context root for anonymous users - i.e /wps/portal, and to change it to /authenticated for authenticated users. It will also change the context root for WSRP portlets to from /wsrp to /remote. Finally it will remove the navigational state from Portal URLs.

**Server: wp85-1, wp85-2**

#### Update wkplc\*.properties with new values

```
cat << EOF | su - was -s /bin/sh -c "tee -a /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
ValidationWpsContextRoot=
ValidationWpsDefaultHome=
ValidationWpsPersonalizedHome=authenticated
ValidationWsrpContextRoot=remote
WpsContextRoot=
WpsDefaultHome=
WpsPersonalizedHome=authenticated
WsrpContextRoot=remote
EOF
su - was -s /bin/sh -c '/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"'
```

**Server: wp85-1**

#### Validate the context root values.

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasPassword=passw0rd -DPortalAdminPwd=passw0rd validate-context-root"
```

**Server: wp85-1**

#### Stop application servers

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/restartServers.py"
nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  nodeAgentCompleteObjectName = AdminControl.completeObjectName('type=NodeAgent,node=' + nodeName + ',process=nodeagent,*')
  if ( nodeAgentCompleteObjectName != '' ):
    servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
    for server in servers:
      serverName = AdminConfig.showAttribute(server, 'name')
      serverCompleteObjectName = AdminControl.completeObjectName('type=Server,node=' + nodeName + ',process=' + serverName + ',*')
      if ( serverCompleteObjectName != '' ):
        print 'stopping ' + nodeName + '/' + serverName
        print AdminControl.stopServer(serverName, nodeName)
      else:
        print nodeName + '/' + serverName + ' is already stopped'
  else:
    print '***' + nodeName + ' is not a application server node! ***'
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/restartServers.py"
```

**Server: wp85-1**

#### Changing the context root values.

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasPassword=passw0rd -DPortalAdminPwd=passw0rd modify-servlet-path modify-servlet-path-portlets"
```

**Server: wp85-1**

#### Removing navigational state from URLs

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasPassword=passw0rd -DPortalAdminPwd=passw0rd configure-nav-stateless-urls"
```

**Server: wp85-1**

#### Restart servers

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/restartServers.py"
nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  nodeAgentCompleteObjectName = AdminControl.completeObjectName('type=NodeAgent,node=' + nodeName + ',process=nodeagent,*')
  if ( nodeAgentCompleteObjectName != '' ):
    servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
    for server in servers:
      serverName = AdminConfig.showAttribute(server, 'name')
      serverCompleteObjectName = AdminControl.completeObjectName('type=Server,node=' + nodeName + ',process=' + serverName + ',*')
      if ( serverCompleteObjectName != '' ):
        print 'stopping ' + nodeName + '/' + serverName
        print AdminControl.stopServer(serverName, nodeName)
      else:
        print nodeName + '/' + serverName + ' is already stopped'
    print 'restarting ' + nodeName + '/nodeagent'
    result = AdminControl.invoke(nodeAgentCompleteObjectName, 'restart', '[true false]')
    print 'waiting 30 secs for ' + nodeName + '/nodeagent to restart'
    sleep(30)
    for server in servers:
      print 'starting ' + nodeName + '/' + serverName
      serverName = AdminConfig.showAttribute(server, 'name')
      print AdminControl.startServer(serverName, nodeName)
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/restartServers.py"
```

**Server: wp85-1**

#### Check for conflicts

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasPassword=passw0rd -DPortalAdminPwd=passw0rd path-conflict-check-full"
```

**Server: wp85-1**

#### Optional manual step: Disable friendly URL redirects.

If the incoming URL does not contain the friendly URL prefix of the addressed page, a URL redirect adds state information to the URL. Use the following steps to disable URL redirects:

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/disableFriendlyUrlRedirect.py"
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
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP ConfigService/', 'friendly.redirect.enabled', 'false')
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/disableFriendlyUrlRedirect.py"
```

The following are *optional manual steps* from the Configuration Wizard.

**Server: wp85-1**

#### Change the JSP components in the Web Resources v70 Library.

In a clustered environment, complete these steps on the primary node only.

1.  Log on to WebSphere Portal.
2.  Go to Applications \> Content \> Web Content Authoring.
3.  Under Preferences, select Edit Shared Settings.
4.  Under Library Selection, add Web Resources v70 to the Selected Libraries list.
5.  Click OK.
6.  Under Item Views, select All Items \> All \> Components \> JSP.
7.  Select every JSP component from the Web Resources v70 library and then click Edit.
8.  Update the Path field for every JSP component with the new context root path.

- The JSP path includes two parts, which are separated by a semi-colon. The first part is the context path to the IBM Web Content Manager extensions web application and then the second part is the path to the JSP. Update the path to the web application.
- For example, the other path might be: /wcmextension;/jsp/html/general/UpdateItem.jsp. If you changed the context root to mynewcontext, change the old path to /mynewcontext/wcmextension;/jsp/html/general/UpdateItem.jsp.

**Server: wp85-1**

#### If your custom themes use Dojo, update your themes to reference the correct Dojo context root.

The default Dojo context root in WebSphere Portal is /wps/portal_dojo. After you run the **modify-servlet-path** and **modify-servlet-path-portlets** tasks, the Dojo context root is changed to include the new value in the **WpsContextRoot** parameter as the prefix. For instance, if the new **WpsContextRoot** value is myco, then the new Dojo context root becomes /myco/portal_dojo. If your theme includes hardcoded references to "/wps/portal_dojo", update those references to the new context root. If you migrated a custom theme, you might find that it has references to /portal_dojo without the /wps prefix. Look for these references in both the WAR file and in the WebDAV storage for your theme.

**Server: wp85-1**

#### Refresh your search collection and regather documents.

1.  Log on to WebSphere Portal as the administrator.
2.  To open the Manage Search portlet, open the administration menu. Then, click Search Administration \> Manage Search.
3.  Click Search Collections.
4.  Click the search collection that you want to update. For example: Default Search Collection.
5.  Start the WebSphere Portal crawler content source for each collection:

- If the documents are not stored in the search collection but a schedule is defined for the crawler, the crawler automatically runs at the scheduled time. You can also start the crawler manually.
- If the documents are already collected, select Regather documents to update the documents with the new context root information.

1.  Click Collections from All Services in the breadcrumb trail and select the next search collection to modify.

**Server: wp85-1**

#### Redeploy the IBM Web Application Bridge to a virtual host.

If you remove the portal context root, Web Application Bridge is disabled. Use the following command to deploy Web Application Bridge to a virtual host:

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasPassword=passw0rd -DPortalAdminPwd=passw0rd deploy-wab-virtual-host -DVirtualHostName=virtualHostName -DVirtualHostAlias=virtualHostAlias"
```

*virtualHostName* is the name of the virtual host; for example, wab_host. *virtualHostAlias* is the DNS alias name that is used to access the applications on the virtual host; for example, wab.portal.com. If the *virtualHostName* and *virtualHostAlias* exist, the existing values are used. The task maps the *virtualHostAlias* on the same URI scheme (http or https) and port that the portal is deployed on.

If your virtual host use a different domain than your portal, then you should remove the SSO domain for LTPA cookies.

```
cat > /tmp/remove-sso-domain.py << EOF
ssoDomain = ''

print 'set single sign-on domain, and enable LTPA interoperability mode'
result = AdminTask.configureSingleSignon('-enable true -domainName ' + ssoDomain + ' -interoperable true -requiresSSL false')

print '***** saving configuration *****'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/remove-sso-domain.py"
```

**Server: wp85-1**

#### Update syndicator and subscriber servers that reference your modified site URL. If you do not use syndication, skip this step.

1.  Log in to the site that syndicates to this instance.
2.  Open the portal administration menu. Click Portal Content \> Syndicators.
3.  Click the edit icon by the syndicator that you want to edit.
4.  Update the URL with the new context root information.
5.  Log in to the site that subscribes to this instance.
6.  Open the portal administration menu. Click Portal Content \> Subscribers.
7.  Click the edit icon of the subscriber that you want to edit. Update the URL with the new context root information.

**Server: wp85-1**

#### Update the personalization publishing server with the new site URL.

If you use a publish server to publish your personalization resources through the Personalization Navigator, the URL of the publish server must be updated to reflect the new site URL.

1.  Navigate to the page that contains the Personalization Navigator.
2.  Select the Publish Server that you need to modify.
3.  Select Edit, and update the URL in the Publish Servlet URL field to reflect the new context root information.
4.  Click Save to store your updates.

### Security Hardening

**Server: wp85-1**

#### Removing internal based repository

```
/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh wp-delete-repository -Dfederated.delete.baseentry=o=defaultWIMFileBasedRealm -Dfederated.delete.id=InternalFileRepository
```

**Server: wp85-1**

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

**Server: wp85-1**

#### Use HTTP forwarding proxy server for outgoing connections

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

**Server: wp85-1**

#### Allowing TLSv1.2 protocols in SSL communications

By default WAS only allows TSL_TLS in their SSL configurations which is a group that only allows SSLv3, and TLSv1.0. This is bad, but luckily we can change to a group that also allows TLSv1.1, and TLSv1.2.

**NB: Do NOT** ***restrict*** **the protocol to only TLSv1.2 if you use LDAPS, as it only supports up to TLSv1.0.**

```
cat > /tmp/allowTls12.py << EOF
sslConfigs = AdminTask.listSSLConfigs('[-all true -displayObjectName true ]').splitlines()
for sslConfig in sslConfigs:
  alias = AdminConfig.showAttribute(sslConfig,'alias')
  if ( alias == 'CellDefaultSSLSettings' or alias == 'NodeDefaultSSLSettings' ):
    scope = AdminConfig.showAttribute(sslConfig,'managementScope')
    scopeName = AdminConfig.showAttribute(scope,'scopeName')
    print 'changing SSL protocol to group SSL_TLSv2 for ' + alias + ' at ' + scopeName
    result = AdminTask.modifySSLConfig('[-alias ' + alias + ' -scopeName ' + scopeName + ' -sslProtocol SSL_TLSv2 ]')

print '+++ saving configuration +++'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/allowTls12.py
```

**Server: wp85-1 wp85-2**

#### Changing to run WAS servers as runtime user

##### Create user and group

```
groupadd -r was
useradd -c "IBM WebSphere Application Server runtime user" -g was -m -s /bin/false -r was
```

##### Change limits configuration from root to was

```
sed -i 's/root             /was              /g' /etc/security/limits.conf
```

**Server: wp85-1**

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

**Server: wp85-1**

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

**Server: wp85-1, wp85-2**

##### Stop nodeagent, and servers

```
/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
```

**Server: wp85-1**

##### Stop DMGR

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
```

**Server: wp85-1**

##### Changing filesystem permissions for dmgr node

```
chown -R was:was /opt/IBM/WebSphere/AppServer/profiles/Dmgr01
```

**Server: wp85-1, wp85-2**

##### Changing filesystem permissions for WebSphere Portal nodes

```
chown -R was:was /opt/IBM/WebSphere/wp_profile
chown -R was:was /opt/IBM/WebSphere/ConfigEngine
chown -R was:was /opt/IBM/WebSphere/PortalServer
```

**Server: wp85-1**

##### Start DMGR

```
su - was -s /bin/sh -c /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
```

**Server: wp85-1, wp85-2**

##### Start nodeagent

```
su - was -s /bin/sh -c /opt/IBM/WebSphere/wp_profile/bin/startNode.sh
```

**Server: wp85-1**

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
 
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/xss-config.py"
```

**Server: wp85ihs-1, wp85ihs-2**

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

Also add the following to \<VirtualHost \*:443\> in **/opt/IBM/HTTPServer/conf/httpd.conf.include**:

```
    <IfModule mod_headers.c>
      # Enforce that cookies have the HttpOnly, and Secure flag set
      Header edit Set-Cookie ^(.*)\$ \$1;HttpOnly;Secure

      # Guarantee HTTPS for 1 Year including Sub Domains 
      # Ref: https://itigloo.com/security/how-to-configure-http-strict-transport-security-hsts-on-apache-nginx/
      Header always set Strict-Transport-Security "max-age=31536000; 
    </IfModule>
```

**Server: wp85ihs-1 wp85ihs-2**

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

**Server: wp85-1**

#### Only allow LTPA SSO cookies using SSL connections

```
cat > /tmp/configureVmmToForceSSL.py << EOF
print "forcing single sign-on to use SSL"
result = AdminTask.configureSingleSignon('-requiresSSL true')

print "*** saving configuration ***"
result = AdminConfig.save()
EOF

su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/configureVmmToForceSSL.py"
```

**Server: wp85-1**

#### Enforce SSL traffic between WebSphere Plugin, and WAS

```
cat > /tmp/configurePluginCustomProperties.py << EOF
import re

def setPluginProperty(pluginProperty, name, value, description='""'):
  print '------------------------------------------------------------------------------'
  print 'processing ' + pluginProperty
  existingProperties = AdminConfig.showAttribute(pluginProperty,'properties').split()
  create = 'true'
  for existingProperty in existingProperties:
    existingProperty = re.sub('^\[','',existingProperty)
    existingProperty = re.sub('\]$','',existingProperty)
    if re.search(name, existingProperty):
      create = 'false'
      matchingProperty = existingProperty
  if create == 'true':
    print 'creating new plugin custom property ' + name + ' with value ' + value
    result = AdminConfig.create('Property', pluginProperty, [['name', name],['value', value],['description', description],['required', 'false']])
  else:
    print 'modifying existing plugin custom property ' + name + ' with value ' + value
    result = AdminConfig.modify(matchingProperty, [['name', name],['value', value],['description', description ],['required', 'false']])

pluginProperties = AdminConfig.list('PluginProperties').splitlines()
for pluginProperty in pluginProperties:
  setPluginProperty(pluginProperty, 'UseInsecure', 'false', 'Specifies that if you want to allow the plug-in to create unsecured connections when secure connections are defined, as was done in previous versions of Websphere Application Server, you need to create the custom property UseInsecure=true.')
  setPluginProperty(pluginProperty, 'StrictSecurity', 'true', 'Indicates that you want to allow the plug-in to enable security compatible with the application server FIPS SP800-131 and TLSv1.2 handshake protocol settings.')

print '+++ saving configuration +++'
result = AdminConfig.save()
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
print 'synchronizing nodes'
result = AdminControl.invoke(dmgr, 'syncActiveNodes', '[false]')

EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/configurePluginCustomProperties.py"
```

**Server: wp85-1**

#### Generate, and propagate plugin-cfg.xml

```
cat > /tmp/update-plg-cfg.py << EOF
cell = AdminControl.getCell()
nodeNames = AdminTask.listNodes().splitlines()
for nodeName in nodeNames:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + nodeName + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    generator = AdminControl.completeObjectName('type=PluginCfgGenerator,*')
    print "Generating plugin-cfg.xml for " + webserverName + " on " + nodeName
    result = AdminControl.invoke(generator, 'generate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell +  ' ' + nodeName + ' ' + webserverName + ' false')
    print "Propagating plugin-cfg.xml for " + webserverName + " on " + nodeName
    result = AdminControl.invoke(generator, 'propagate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + nodeName + ' ' + webserverName)
    print "Propagating keyring for " + webserverName + " on " + nodeName
    result = AdminControl.invoke(generator, 'propagateKeyring', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + nodeName + ' ' + webserverName)
    webserverCON = AdminControl.completeObjectName('type=WebServer,*')
    print "Stopping " + webserverName + " on " + nodeName
    result = AdminControl.invoke(webserverCON, 'stop', '[' + cell + ' ' + nodeName + ' ' + webserverName + ']')
    print "Starting " + webserverName + " on " + nodeName
    result = AdminControl.invoke(webserverCON, 'start', '[' + cell + ' ' + nodeName + ' ' + webserverName + ']')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/update-plg-cfg.py"
```

**Server: wp85ihs-1, wp85ihs-2**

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

**Server: wp85-1**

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

**Server: wp85-1**

#### Virtual Portal for public pages

Never expose the root portal to an internet audience. Even if someone breaches the virtual portal then they can't do as much damage.

Create a VP using the following CE task

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh \
create-virtual-portal \
-DVirtualPortalTitle=example.com \
-DVirtualPortalContext=example \
-DVirtualPortalHostName=example.com"
```

**Server: wp85ihs-1, wp85ihs-2**

If you don't have a proper reverse proxy such as ISAM,. Then ensure that users from the internet can only connect to the virtual portal, and internal users can still connect to the root portal.

We'll need three keystores - one shared for the public certificates, and one for each IHS' internal address. The reason having separate certificates is that if you include your internal address in your public certificate, then you both reveal the internal address to the public, as it's defined in the certificate as a SAN or CN. Also you would need two public SSL certificates rather than just one public certificates shared between the two IHS'es, and two internal certificates signed with your own custom CA.

So the internal certificates should look as following:

`CN: wp85ihs-1.dmz.example.com `(wp85ihs-2 on 2nd IHS of course)

`SAN: DNS:wp85ihs-1.dmz.example.com `(again wp85ihs-2 on 2nd IHS of course)

`SAN: DNS:wp85ihs.dmz.example.com `(internal load balancer)

And the shared public certificate should look as following:

```
CN: example.com
SAN: DNS:example.com
SAN: DNS:www.example.com
```

You'll also need an additional IP address, because you can only bind one SSL certificate to one address.

So wp85ihs-1's FQDN IP address is 10.0.124.53, and we'll then use 10.0.124.153 for public certificate. wp85ihs-2's FQDN is 10.0.124.54, and we'll use 10.0.124.154 it's public certificate.

Replace the old SSL configuration:

```
# SSL Configuration
<IfModule mod_ibm_ssl.c>
…
</IfModule>
```

With the following (remember to replace wp85ihs-1, and IP addresses with 2nd IHS's hostname, and IP addresses on wp85ihs-2).

```
# SSL Configuration
<IfModule mod_ibm_ssl.c>
  # Make specific entry for the internal virtual host
  NameVirtualHost 10.0.124.53:443

  # Make a catchall entry for all other
  NameVirtualHost *:443

  # This is just to instruct IHS to listen to port 443/tcp
  Listen 443

  # Create  log format based on the combined format, which included
  # SSL information
  LogFormat "%h %l %u %t %v %V \"%r\" \"%{User-Agent}i\" SSL=%{HTTPS}e SSL_PROTOCOL_VERSION=%{SSL_PROTOCOL_VERSION}e CIPHERS=%{HTTPS_CIPHER}e  SSL_CLIENT_CN=%{SSL_CLIENT_CN}e  %>s %b" sslcombined

  # This Virtual Host will catch all requests for virtual hosts
  # not defined, and redirect them to https://example.com.
  <VirtualHost *:443>
    # Tell IHS to catch any requests not specified - Although using an asterisk
    # not specified as supported, it does seem to work.
    ServerName *

    # Redirect any request to https://example.com
    <IfModule mod_rewrite.c>
      RewriteEngine On
      RewriteRule (.*) https://example.com
    </IfModule>

    # Don't refer to the default index page that redirects a user 
    # to /wps/portal. (this could be any file in htdocs)
    DirectoryIndex ihsindex.html

    # Enable SSL for Virtual Host
    SSLEnable

    # Use the FIPS 140-2 validated cryptographic modules and ciphers 
    # available in the bundled GSKit library.
    SSLFIPSEnable

    # Only allow TLSv1.2
    SSLProtocolEnable TLSv12

    # And disable all other SSL protocols
    SSLProtocolDisable SSLv2 SSLv3 TLSv1 TLSv11

    # Only allow TLSv12 ciphers
    SSLCipherSpec TLSv12

    # Create a specific virtual host error log
    ErrorLog logs/catchall-error.log

    # Create a specific virtual host log file with the custom ssl log format
    CustomLog  logs/catchall-access.log sslcombined
  </VirtualHost>

  # This virtual host will send all traffic to the actual virtual portal
  <VirtualHost *:443>
    ServerName example.com
    SSLEnable
    SSLFIPSEnable
    SSLProtocolEnable TLSv12
    SSLProtocolDisable SSLv2 SSLv3 TLSv1 TLSv11
    SSLCipherSpec TLSv12
    ErrorLog logs/example.com-error.log
    CustomLog  logs/example.com-access.log sslcombined
  </VirtualHost>

  # This virtual host will redirect traffic to https://example.com
  # This virtual host isn't strictly necessary because of the "catch
  # all", but it serves more as an example if you have multiple virtual
  # portals, and want to ensure the www.<virtual portal name> is sent to
  # the virtual host corresponding actual virtual portal, rather than a
  # default virtual portal, as defined in the "catch all" virtual host.
  <VirtualHost *:443>
    ServerName www.example.com
    <IfModule mod_rewrite.c>
      RewriteEngine On
      RewriteRule (.*) https://example.com
    </IfModule>
    SSLEnable
    SSLFIPSEnable
    SSLProtocolEnable TLSv12
    SSLProtocolDisable SSLv2 SSLv3 TLSv1 TLSv11
    SSLCipherSpec TLSv12
    ErrorLog logs/www.example.com-error.log
    CustomLog  logs/www.example.com-access.log sslcombined
  </VirtualHost>

  # This virtual host will allow access to the root portal. But only 
  # the network
  # 172.16.226.0/24 is allowed to connect
  <VirtualHost 10.0.124.53:443>
    ServerName ${HOSTNAME}.dmz.example.com
    ServerAlias wp85ihs.dmz.example.com
    SSLEnable
    SSLFIPSEnable
    SSLProtocolEnable TLSv12
    SSLProtocolDisable SSLv2 SSLv3 TLSv1 TLSv11
    SSLCipherSpec TLSv12
    <Location />
      Order Deny,Allow
      Deny from all
      Allow from 172.16.226.0/24
    </Location>
    ErrorLog logs/${HOSTNAME}.dmz.example.com-error.log
    CustomLog  logs/${HOSTNAME}.dmz.example.com-access.log sslcombined
    Keyfile "/opt/IBM/HTTPServer/conf/${HOSTNAME}.dmz.example.com.kdb"
    SSLStashFile "/opt/IBM/HTTPServer/conf/${HOSTNAME}.dmz.example.com.sth"
  </VirtualHost>
  # Uncomment to enable SSL tracing
  #SSLTrace

  # Disable SSL requests from here on
  SSLDisable

  # Define default SSL keystores, and stash file. These can also be defined
  # for each virtual host, if you don't want to expose internal hostnames
  # for public address
  # Define the server configuration default certificate
  SSLServerCert $HOSTNAME.dmz.example.com

  # Server configuration default keystore
  Keyfile "/opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb"

  # Default keystore stash file
  SSLStashFile "/opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.sth"
</IfModule>
```

And remember to restart IHS

```
/opt/IBM/HTTPServer/bin/apachectl stop && \
sleep 5 && \
/opt/IBM/HTTPServer/bin/apachectl start
```

NB: This configuration expect that you have configured IHS to redirect all HTTP request to HTTPS, as show a few cells above.

**Server: wp85-1 wp85-2**

#### Remove saved passwords from wkplc\*.properties files

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh delete-passwords -DwasPassword=passw0rd"
```

Also remember to delete wkplc parent file

```
rm -f /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

### OnDemand Router configuration \*\*\*TO BE WRITTEN\*\*\*

| **Server** | **Task** |
|------------|----------|
| wp85-1     |          |

## Audit logging, logging level, and log management

### [Change JVM log rotation](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.i62cnci3lqrn)

### [Change JVM trace level, and log](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.vrbps2daajfo)

### [Change JVM log location](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.67xspnw0fu7u)

### [Change dump directory](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.gz981cdolrch)

### [Enable WAS security auditing](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.ot7ogga26i64)

### Enable WP Audit Service

Ref. http://www.ibm.com/support/knowledgecenter/SSHRKX_8.0.0/admin/sec_audit.html

**Server: wp85-1**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/configureWpAuditService.py"
auditLogFileName = 'logs/WebSphere_Portal/wp_audit_\$CREATE_TIME.log'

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
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.service.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.logging.class', 'com.ibm.wps.services.audit.logging.impl.AuditLoggingImpl')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.logFileName',auditLogFileName)
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.showTransactionID.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.projects.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.groupEvents.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.userEvents.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.portletEvents.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.roleEvents.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.roleBlockEvents.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.ownerEvents.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.resourceEvents.enable', 'false')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.externalizationEvents.enable', 'false')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.userInGroupEvents.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.webModuleEvents.enable', 'false')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.domainAdminDataEvents.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.designerDeployServiceEvents.enable', 'false')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.impersonationEvents.enable', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.taggingEvents.enable', 'false')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.ratingEvents.enable', 'false')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.projectPublishEvents.enable', 'false')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.customevents', 'com.ibm.workplace.wcm.services.editions.EditionsAuditLogger')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP AuditService/', 'audit.vanityURLEvents.enable', 'false')
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/configureWpAuditService.py"
```

### Enable Portal Load Monitoring (PLM)

Ref http://www.ibm.com/support/knowledgecenter/SSHRKX_8.0.0/dev/plmc.html

#### Enable PLM for Portal

**Server: wp85-1**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/enableWpPortletLoadMonitoring.py"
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
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP ConfigService/', 'com.ibm.wps.plm.enabled', 'true')
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP ConfigService/', 'com.ibm.wps.plm.statistics.requestnumber', '50')
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/enableWpPortletLoadMonitoring.py"
```

**Server: wp85-1, wp85-2**

#### Restart cell

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers"
```

**Server: wp85-1**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh"
```

**Server: wp85-1, wp85-2**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/startNode.sh" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/startServer.sh WebSphere_Portal"
```

#### Set max, and min requests on login portlet

Do the same to any additional portlets to which you want to set a max, and min request preference.

**Server**

```
Task
```

**wp85-1**

First export the portlet webmod release data.

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/exportLoginPortletWebmod.xml"
<?xml version="1.0" encoding="UTF-8"?>
<request xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_8.0.0.xsd" type="export">
  <portal action="locate">
    <web-app action="export" uid="login.war.webmod"/>
  </portal>
</request>
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/PortalServer/bin/xmlaccess.sh -in /tmp/exportLoginPortletWebmod.xml -user wpsadmin -password passw0rd -out /tmp/exportedloginPortletWebmod.xml -url http://localhost:10039/wps/config"
```

**wp85-1**

That will produce an XML output such as below:

```
cat /tmp/exportedloginPortletWebmod.xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- IBM WebSphere Portal/8.5 build 20160901-1838 exported on Fri Oct 14 12:06:37 CEST 2016 from portal.example.com/172.16.226.128 virtual portal: none (default virtual portal) -->
<!-- 1 [web-app Z1_00000000000000A0BR2B300IG4 uid=login.war.webmod] -->
<!-- 2 [servlet ZV_00000000000000A0BR2B300IG2] -->
<!-- 3 [portlet-app Z2_00000000000000A0BR2B300IG6 name=wp.ap.login uid=login.war] -->
<!-- 4 [portlet Z3_00000000000000A0BR2B300094 name=Login Portlet] -->
<request build="20160901-1838" type="update" version="8.5.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_8.5.0.xsd">
    <portal action="locate">
        <web-app action="update" active="true" domain="rel" objectid="Z1_00000000000000A0BR2B300IG4" removable="true" uid="login.war.webmod">
            <url>file://localhost/$archive_root$/login.war.webmod/login.war</url>
            <context-root>/wps/PA_Login_Portlet_App</context-root>
            <display-name>PA_Login_Portlet_App</display-name>
            <access-control externalized="false" owner="undefined" private="false"/>
            <servlet action="update" active="true" domain="rel" name="Login Portlet" objectid="ZV_00000000000000A0BR2B300IG2" remote-cache-dynamic="false"/>
            <portlet-app action="update" active="true" defaultlocale="en" domain="rel" name="wp.ap.login" objectid="Z2_00000000000000A0BR2B300IG6" uid="login.war">
                <access-control externalized="false" owner="undefined" private="false">
                    <role actionset="User" update="set">
                        <mapping subjectid="anonymous portal user" subjecttype="user" update="set"/>
                        <mapping subjectid="all authenticated portal users" subjecttype="user_group" update="set"/>
                    </role>
                </access-control>
                <portlet action="update" active="true" defaultlocale="en" domain="rel" name="Login Portlet" objectid="Z3_00000000000000A0BR2B300094" provided="false" servletref="ZV_00000000000000A0BR2B300IG2" uniquename="wps.p.Login">
                    <access-control auth-level="default" externalized="false" owner="undefined" private="false"/>
                </portlet>
            </portlet-app>
        </web-app>
    </portal>
    <status element="all" result="ok"/>
</request>
```

**wp85-1**

Modify exported XML as following (although most lines are cut away, please notice the preferences in bold, which are added):

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/exportedloginPortletWebmod.xml"
<?xml version="1.0" encoding="UTF-8"?>
<request build="20160901-1838" type="update" version="8.5.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_8.5.0.xsd">
    <portal action="locate">
        <web-app action="update" active="true" domain="rel" objectid="Z1_00000000000000A0BR2B300IG4" uid="login.war.webmod">
            <url>file://localhost/$archive_root$/login.war.webmod/login.war</url>
            <context-root>/wps/PA_Login_Portlet_App</context-root>
            <display-name>PA_Login_Portlet_App</display-name>
            <portlet-app action="update" domain="rel" name="wp.ap.login" objectid="Z2_00000000000000A0BR2B300IG6">
                <portlet action="update" domain="rel" name="Login Portlet" objectid="Z3_00000000000000A0BR2B300094" uniquename="wps.p.Login">
                    <preferences name="com.ibm.wps.pe.plm.average.time.processing" update="remove"/>
                    <preferences name="com.ibm.wps.pe.plm.maxrequest" update="remove"/>
                    <preferences name="com.ibm.wps.pe.plm.minrequest" update="remove"/>
                </portlet>
            </portlet-app>
        </web-app>
    </portal>
</request>
EOF
```

**wp85-1**

And then import the release data

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/PortalServer/bin/xmlaccess.sh -in /tmp/exportedloginPortletWebmod.xml -user wpsadmin -password passw0rd -url http://localhost:10039/wps/config"
```

**wp85-1**

You can run Tasks.xml for an immediate resource clean-up in Portal

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/PortalServer/bin/xmlaccess.sh -in /opt/IBM/WebSphere/PortalServer/doc/xml-samples/Task.xml -user wpsadmin -password passw0rd -url http://localhost:10039/wps/config"
```

## Single sign-on configuration

### [Enable SPNEGO SSO](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.6omrcwoao10e)

### Enable SAML

ADFS will send email in the mail attribute, and WAS will use the mail as the principal attribute.

**Server: wp85-1**

#### Install SAML SP application on PortalCluster

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -username wasadmin -password passw0rd -f /opt/IBM/WebSphere/AppServer/bin/installSamlACS.py install PortalCluster"
```

**Server: wp85-1**

#### Map SAML SP application to webserver1

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/map_samlsp_app_to_webserver.py"
cell = AdminControl.getCell()
print 'map WebSphereSamlSPWeb.war to PortalCluster, and webservers'
mapModulesToServer = 'WebSphere:cell=' + cell + ',cluster=PortalCluster'
unmanagedNodeNames = AdminTask.listUnmanagedNodes().splitlines()
for unmanagedNodeName in unmanagedNodeNames:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + unmanagedNodeName + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    mapModulesToServer = mapModulesToServer + '+WebSphere:cell=' + cell + ',node=' + unmanagedNodeName + ',server=' + webserverName

result = AdminApp.edit('WebSphereSamlSP', '[ -MapModulesToServers [[ WebSphereSamlSPWeb WebSphereSamlSPWeb.war,WEB-INF/web.xml ' + mapModulesToServer + ']]]' )

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
result = AdminControl.invoke(dmgr, 'multiSync', '[false]')

nodeNames = AdminTask.listNodes().splitlines()
for nodeName in nodeNames:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + nodeName + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    generator = AdminControl.completeObjectName('type=PluginCfgGenerator,*')
    print 'Generating plugin-cfg.xml for ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(generator, 'generate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell +  ' ' + nodeName + ' ' + webserverName + ' false')
    print 'Propagating plugin-cfg.xml for ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(generator, 'propagate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + nodeName + ' ' + webserverName)
    print 'Propagating keyring for ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(generator, 'propagateKeyring', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + nodeName + ' ' + webserverName)
    webserverCON = AdminControl.completeObjectName('type=WebServer,*')

managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  applicationServers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for applicationServer in applicationServers:
    applicationServerName = AdminConfig.showAttribute(applicationServer, 'name')
    if applicationServerName == 'SamlServer_' + managedNodeName:
      print 'starting WebSphereSamlSP on ' + managedNodeName
      appManager = AdminControl.queryNames('type=ApplicationManager,process=SamlServer_' + managedNodeName + ',*')
      result = AdminControl.invoke(appManager, 'startApplication','WebSphereSamlSP')
EOF
```

`su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/map_samlsp_app_to_webserver.py`"

**Server: wp85-1**

#### Create SAML keystores for SP personal certificate, and IdP public certificate

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/create-saml-keystores.py"
cell = AdminControl.getCell()
print 'creating key store for SAML certificates at cell scope'
result = AdminTask.createKeyStore('[-keyStoreName SAMLKeyStore -scopeName (cell):' + cell + ' -keyStoreDescription "Key store for SAML certificates" -keyStoreLocation \${CONFIG_ROOT}/cells/' + cell + '/saml.p12 -keyStorePassword WebAS -keyStorePasswordVerify WebAS -keyStoreType PKCS12 -keyStoreInitAtStartup false -keyStoreReadOnly false -keyStoreStashFile false -keyStoreUsage SSLKeys ]')
print '******* saving configuration *******'
result = AdminConfig.save()
print 'adding Example CA to keystore'
result = AdminTask.addSignerCertificate('[-keyStoreName SAMLKeyStore -keyStoreScope (cell):' + cell + ' -certificateFilePath /net/main/srv/common-setup/ssl/cacert.pem -base64Encoded true -certificateAlias example-ca ]')
print 'creating selfsigned SAML certificate'
result = AdminTask.createSelfSignedCertificate('[-signatureAlgorithm SHA1withRSA -keyStoreName SAMLKeyStore -keyStoreScope (cell):' + cell + ' -certificateAlias samlSP-certificate -certificateVersion -certificateSize 2048 -certificateCommonName samlSP-certificate -certificateValidDays 365 ]')
print '******* saving configuration *******'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -username wasadmin -password passw0rd -f /tmp/create-saml-keystores.py"
```

**Server: wp85-1**

#### Create SAML TAI SP configuration

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/enable-saml.py"
print 'adding SAML TAI'
result = AdminTask.addSAMLTAISSO('-enable true -acsUrl https://wp85ihs.dmz.example.com:443/samlsps/wps -trustStoreName SAMLKeyStore -keyStoreName SAMLKeyStore -keyAlias samlSP-certificate -keyName samlSP-certificate -keyPassword WebAS -errorPage https://adfs.example.com/adfs/ls/IdpInitiatedSignOn.aspx?loginToRp=https://wp85ihs.dmz.example.com:443/samlsps/wps -idMap localRealm') 
print '******* saving configuration *******'
result = AdminConfig.save()
print 'setting additional SAML TAI properties'
result = AdminTask.configureInterceptor('[-interceptor com.ibm.ws.security.web.saml.ACSTrustAssociationInterceptor -customProperties ["sso_1.sp.targetUrl=https://wp85ihs.dmz.example.com/wps/myportal","sso_1.sp.principalName=uid","sso_1.sp.acsErrorPage=https://adfs.example.com/adfs/ls/IdpInitiatedSignOn.aspx?loginToRp=https://wp85ihs.dmz.example.com:443/samlsps/wps","sso_1.sp.useRealm=ldap.example.com:636","sso_1.sp.login.error.page=https://adfs.example.com/adfs/ls/IdpInitiatedSignOn.aspx?loginToRp=https://wp85ihs.dmz.example.com:443/samlsps/wps","sso_1.sp.useRealm=ldap.example.com:636","sso_1.sp.filter=request-url%=/wps/myportal"] ]') 
print '******* saving configuration *******'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -username wasadmin -password passw0rd -f /tmp/enable-saml.py"
```

**Server: wp85-1**

#### Sync cell

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/syncAllNodes.py"
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  nodeCompleteObjectName = AdminControl.completeObjectName('type=NodeSync,node=' + node + ',*')
  if ( nodeCompleteObjectName != '' ):
    nodeAgentCompleteObjectName = AdminControl.completeObjectName('type=ConfigRepository,node=' + node + ',process=nodeagent,*')
    print 'performing full resynchronize on ' + node
    result = AdminControl.invoke(nodeCompleteObjectName, 'sync')
    result = AdminControl.invoke(nodeAgentCompleteObjectName, 'refreshRepositoryEpoch')
    result = AdminControl.invoke(cellCompleteobjectName, 'syncNode', '[' + node + ']')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/syncAllNodes.py"
```

**Server: wp85-1, wp85-2**

#### Restart cell

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers"
```

**Server: wp85-1**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh"
```

**Server: wp85-1, wp85-2**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/startNode.sh"
```

**Server: wp85-1**

#### Retrieve IDP metadata from ADFS server

ADFS sends the XML meta data as one line which makes it easier to delete nodes, and both subnode occurrences of \<RoleDescriptor …\>...\</RoleDescriptor\> using sed. And in the end we format the XML using xmllint, so it's easier to read.

```
curl https://adfs.example.com/FederationMetadata/2007-06/FederationMetadata.xml | sed 's|<RoleDescriptor.*/RoleDescriptor>||g' | xmllint -format - > /tmp/samlidp.xml
```

**Server: wp85-1**

#### Add idp certificate to SAML keystore

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/add_idp.py"
cell = AdminControl.getCell()
result = AdminTask.importSAMLIdpMetadata('-idpMetadataFileName /tmp/samlidp.xml -idpId 1 -ssoId 1 -signingCertAlias "ADFS Signing - adfs.example.com"')
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/add_idp.py"
```

**Server: wp85-1, wp85-2**

#### Restart cell

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers"
```

**Server: wp85-1**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh"
```

**Server: wp85-1, wp85-2**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/startNode.sh" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/startServer.sh WebSphere_Portal"
```

**Server: wp85-1**

#### Export SAML SP metadata to IHS, and import it into ADFS

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/export_samlsp_data.py"
print 'exporting SAML SP meta data into /tmp/spdata.xml'
result = AdminTask.exportSAMLSpMetadata('-spMetadataFileName /tmp/spdata.xml -ssoId 1')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/export_samlsp_data.py"
```

**Server: wp85ihs-1, wp85ihs-2**

#### Enable WebDAV upload in the IHS administration server

It's so you can upload the SAML SP metadata XML file through IHS Administration Server to the IHS web server.

```
mkdir /opt/IBM/HTTPServer/htdocs/saml
chown ihs:ihs /opt/IBM/HTTPServer/htdocs/saml
mkdir -p /opt/IBM/HTTPServer/var/admin
chown ihs:ihs /opt/IBM/HTTPServer/var/admin

cat >> /opt/IBM/HTTPServer/conf/admin.conf << EOT
# Allow WebDAV upload of SAML metadata XML
LoadModule dav_module modules/mod_dav.so
LoadModule dav_fs_module modules/mod_dav_fs.so

DAVLockDB var/admin/webdav_lock.db

<Directory "/opt/IBM/HTTPServer/htdocs/saml">
    Options FollowSymLinks
    AllowOverride None
    Order allow,deny
    Allow from all
</Directory>

Alias /saml /opt/IBM/HTTPServer/htdocs/saml

<Location /saml>
    Options Indexes
    DAV On
    AuthType Basic
    AuthName "saml"
    AuthUserFile conf/admin.passwd
    Require valid-user
</Location>

EOT
/opt/IBM/HTTPServer/bin/adminctl restart
```

**Server: wp85-1**

#### Upload the file to IHS from the DMGR

```
curl --noproxy wp85ihs-1.dmz.example.com --user ihsadmin:passw0rd --upload-file /tmp/spdata.xml https://wp85ihs-1.dmz.example.com:8008/saml/

curl --noproxy wp85ihs-2.dmz.example.com --user ihsadmin:passw0rd --upload-file /tmp/spdata.xml https://wp85ihs-2.dmz.example.com:8008/saml/
```

**Server: adfs01**

#### Enable TLSv12 for Powershell  cmdlets

Open Powershell, and write

```
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```

**Server: adfs01**

#### Add WAS to ADFS SAML IdP as a SP

```
$IssuanceAuthorizationRules = '@RuleTemplate = "AllowAllAuthzRule" => issue(Type = "http://schemas.microsoft.com/authorization/claims/permit", Value = "true");'

$IssuanceTransformRules = '@RuleTemplate = "LdapClaims"' + "`n" +`
 '@RuleName = "Outgoing claims"' + "`n" +`
 'c:[Type == "http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname", Issuer == "AD AUTHORITY"] => issue(store = "Active Directory", types = ("mail"), query = ";mail;{0}", param = c.Value);' + "`n" +`
 "`n" +`
 '@RuleTemplate = "MapClaims"' + "`n" +`
 '@RuleName = "Incoming username claim"' + "`n" +`
 'c:[Type == "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn"] => issue(Type = "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier", Issuer = c.Issuer, OriginalIssuer = c.OriginalIssuer, Value = c.Value, ValueType = c.ValueType, Properties["http://schemas.xmlsoap.org/ws/2005/05/identity/claimproperties/format"] = "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress");'

Add-ADFSRelyingPartyTrust `
-Name 'wp85ihs.dmz.example.com' `
-Enabled 1 `
-EncryptClaims 1 `
-AutoUpdateEnabled 1 `
-MonitoringEnabled 1 `
-IssuanceAuthorizationRules $IssuanceAuthorizationRules `
-IssuanceTransformRules $IssuanceTransformRules `
-MetadataURL 'https://wp85ihs.dmz.example.com/saml/spdata.xml'
```

That's it.

Technically speaking WAS doesn't currently support SP initiated logins, so you must login to ADFS first, and then from there ADFS sends you back to WAS.

Its because WAS SAML TAI have been instructed to send you to an ADFS URL for signing into the Portal relaying party trust for portal, https://adfs.example.com/adfs/ls/IdpInitiatedSignOn.aspx?loginToRp=https://wp85ihs.dmz.example.com:443/samlsps/wps, and you'll be redirected back to WAS afterwards.

Alternatively you can just open https://adfs.example.com/adfs/ls/idpinitiatedsignon to get a list of relaying party trusts to log into.

(I have it from good authority that SP initiated login is soon going to be added in an upcoming WAS fix pack.)

### Alternative ADFS Relying Party Trust claims

The rulesets above allows all AD users, and only sends the user emails as subject. Here's some typical changes.

**Server: adfs01**

#### Restrict access to a specific group in AD

My group Portal Users groups in AD have the following SID, S-1-5-21-2010200135-1795207619-378362730-2139.

```
$IssuanceAuthorizationRules = '@RuleTemplate = "Authorization"' + "`n" +`
 '@RuleName = "Permitted Group SID"' + "`n" +`
 'c:[Type == "http://schemas.microsoft.com/ws/2008/06/identity/claims/groupsid", Value =~ "^(?i)S-1-5-21-2010200135-1795207619-378362730-2139$"] => issue(Type = "http://schemas.microsoft.com/authorization/claims/permit", Value = "PermitUsersWithClaim");' + "`n"

$IssuanceAuthorizationRuleSet = New-ADFSClaimRuleSet `
-ClaimRule $IssuanceAuthorizationRules

Set-ADFSRelyingPartyTrust `
-TargetName wp85ihs.dmz.example.com `
-IssuanceAuthorizationRules $IssuanceAuthorizationRuleSet.ClaimRulesString
```

**Server: adfs01**

#### Set subject to UPN, and add a lot more attributes to the assertion

```
$IssuanceTransformRules = '@RuleTemplate = "LdapClaims"' + "`n" +`
 '@RuleName = "Outgoing claims"' + "`n" +`
 'c:[Type =="http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname", Issuer == "AD AUTHORITY"] => issue(store = "Active Directory", types = ("companyName", "departmentNumber", "displayName", "mail", "employeeId", "employeeType", "givenName", "ou", "o", "uid", "st", "street", "sn", "telephoneNumber", "title", "groups", "userPrincipalName"), query = ";company,department,displayName,mail,employeeID,employeeType,givenName,ou,o,sAMAccountName,st,street,sn,telephoneNumber,title,tokenGroups,userPrincipalName;{0}", param = c.Value);' + "`n" +`
 "`n" +`
 '@RuleTemplate = "MapClaims"' + "`n" +`
 '@RuleName = "Incoming username claim"' + "`n" +`
 'c:[Type == "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn"] => issue(Type = "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier", Issuer = c.Issuer, OriginalIssuer = c.OriginalIssuer, Value = c.Value, ValueType = c.ValueType, Properties["http://schemas.xmlsoap.org/ws/2005/05/identity/claimproperties/format"] = "http://schemas.xmlsoap.org/claims/UPN");' + "`n"

$IssuanceTransformRuleSet = New-ADFSClaimRuleSet `
-ClaimRule $IssuanceTransformRules

Set-ADFSRelyingPartyTrust `
-TargetName wp85ihs.dmz.example.com `
-IssuanceTransformRules $IssuanceTransformRuleSet.ClaimRulesString
```

### Alternative SAML TAI properties

**Server: wp85-1**

#### Use SAML mail attribute as principal name

If your LDAP DN is uid=john.doe@example.com

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/update-samltai-properties.py"
print 'set SAML TAI login attribute to mail'
result = AdminTask.configureInterceptor('[-interceptor com.ibm.ws.security.web.saml.ACSTrustAssociationInterceptor -customProperties ["sso_1.sp.principalName=mail"] ]') 
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -username wasadmin -password passw0rd -f /tmp/update-samltai-properties.py"
```

**Server: wp85-1**

#### Tell SAML to allow users to login with their LDAP password

I.e. don't redirect any 403 status to the ADFS server.

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/update-samltai-properties.py"
print 'configure SAML TAI not require a session SAML token cookie before attempting login'
result = AdminTask.configureInterceptor('[-interceptor com.ibm.ws.security.web.saml.ACSTrustAssociationInterceptor -customProperties ["sso_1.sp.login.error.page=","sso_1.sp.acsErrorPage=","sso_1.sp.filter=VPscope==base"] ]') 
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -username wasadmin -password passw0rd -f /tmp/update-samltai-properties.py"
```

### Deleting SAML configuration (if needed)

**Server: wp85-1**

#### Removing configuration

```
cat > /tmp/delete_saml_configuration.py << EOF
print "deleting IdP partner 1"
print AdminTask.deleteSAMLIdpPartner('-ssoId 1 -idpId 1')
print "all remaining SAML configuration"
print AdminTask.deleteSAMLTAISSO()
print "removing SAML TAI"
print AdminTask.unconfigureInterceptor('[-interceptor com.ibm.ws.security.web.saml.ACSTrustAssociationInterceptor ]')
print "+++ saving configuration"
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/delete_saml_configuration.py"
```

**Server: wp85-1**

#### Removing SAML components

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /opt/IBM/WebSphere/AppServer/bin/installSamlACS.py remove"
```

**Server: wp85-1**

#### Remove SAML keystore

```
cat > /tmp/delete_saml_keystore.py << EOF
cell = AdminControl.getCell()
print "deleting SAML keystore"
result = AdminTask.deleteKeyStore('[-keyStoreName SAMLKeyStore -scopeName (cell):' + cell + ' -removeKeyStoreFile true ]')
print "+++ saving configuration"
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/delete_saml_keystore.py"
```

**Server: wp85-1**

#### Sync cell

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/syncAllNodes.py"
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  nodeCompleteObjectName = AdminControl.completeObjectName('type=NodeSync,node=' + node + ',*')
  if ( nodeCompleteObjectName != '' ):
    nodeAgentCompleteObjectName = AdminControl.completeObjectName('type=ConfigRepository,node=' + node + ',process=nodeagent,*')
    print 'performing full resynchronize on ' + node
    result = AdminControl.invoke(nodeCompleteObjectName, 'sync')
    result = AdminControl.invoke(nodeAgentCompleteObjectName, 'refreshRepositoryEpoch')
    result = AdminControl.invoke(cellCompleteobjectName, 'syncNode', '[' + node + ']')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/syncAllNodes.py"
```

**Server: wp85-1, wp85-2**

#### Restart cell

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers"
```

**Server: wp85-1**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh"
```

**Server: wp85-1, wp85-2**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/startNode.sh" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/startServer.sh WebSphere_Portal"
```

**Server: adfs01**

#### Remove relying party trust from ADFS

```
Remove-AdfsRelyingPartyTrust -TargetName wp85ihs.dmz.example.com
```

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

dscontrol cluster add wp85.example.com
dscontrol cluster set wp85.example.com proportions 49 50 1 0

dscontrol port add wp85.example.com@80 selectionalgorithm connection
dscontrol port set wp85.example.com@80 staletimeout 6400
dscontrol port set wp85.example.com@80 weightbound 20

dscontrol server add wp85.example.com@80@wp85-1.dmz.example.com
dscontrol server set wp85.example.com@80@wp85-1.dmz.example.com weight 5
dscontrol server add wp85.example.com@80@wp85-2.dmz.example.com
dscontrol server set wp85.example.com@80@wp85-2.dmz.example.com weight 14

dscontrol port add wp85.example.com@443 selectionalgorithm connection
dscontrol port set wp85.example.com@443 staletimeout 6400
dscontrol port set wp85.example.com@443 weightbound 20

dscontrol server add wp85.example.com@443@wp85-1.dmz.example.com
dscontrol server set wp85.example.com@443@wp85-1.dmz.example.com weight 5
dscontrol server add wp85.example.com@443@wp85-2.dmz.example.com
dscontrol server set wp85.example.com@443@wp85-2.dmz.example.com weight 14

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
/opt/IBM/WebSphere/Edge/ULB/bin/dscontrol server report wp85.example.com@80@
/opt/IBM/WebSphere/Edge/ULB/bin/dscontrol server report wp85.example.com@443@
```

**Server: wp85ihs-1 wp85ihs-2**

#### Add Edge cluster IP to webservers loopback device

```
ip -4 addr add $(host wp85.example.com | sed 's/^.*has address //g')/32 dev lo
```

## Creating SysV start-stop scripts

### WebSphere Application Servers

**Server: wp85-1**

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

**Server: wp85-1, wp85-2**

```
/opt/IBM/WebSphere/AppServer/bin/wasservice.sh \
-add ${HOSTNAME}-B-Node01-nodeagent \
-serverName nodeagent \
-profilePath /opt/IBM/WebSphere/wp_profile \
-userid was \
-wasHome /opt/IBM/WebSphere/AppServer \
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
-stopArgs "-username cwadmin -password passw0rd"
chkconfig ${HOSTNAME}-D-Node01Cell-server1_was.init off
```

If you DON’T want the WAS servers to start at boot then run:

```
chkconfig ${HOSTNAME}-C-Node01-WebSphere_Portal_was.init off
chkconfig ${HOSTNAME}-B-Node01-nodeagent_was.init off
```

**Server: wp85-1, wp85-2**

The su command in the WAS SysV scripts is broken, so here's how to fix it.

```
sed -i 's|su -c "\\"${startCmd}\\" \\"${SERVERNAME}\\" ${STARTARGS} $@" ${RUNASUSER}|su - ${RUNASUSER} -s /bin/sh -c "\\"${startCmd}\\" \\"${SERVERNAME}\\" ${STARTARGS} $@"|' /etc/init.d/*_was.init
sed -i 's|su -c "\\"${stopCmd}\\" \\"${SERVERNAME}\\" ${STOPARGS} $@" ${RUNASUSER}|su - ${RUNASUSER} -s /bin/sh -c "\\"${stopCmd}\\" \\"${SERVERNAME}\\" ${STOPARGS} $@"|' /etc/init.d/*_was.init
```

### IBM HTTP Servers

**Server: wp85ihs-1 wp85ihs-2**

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

**Server: wp85ihs-1 wp85ihs-2**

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

ULB_HOST="wp85.example.com"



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

### Enable Light mode

Light mode just tells the WAS server to start certain applications to not start at until called, which improves JVM start time.

**Server: wp85-1**

```
cat << EOT | su - was -s /bin/sh -c "tee -a /opt/IBM/WebSphere/wp_profile/PortalServer/config/StartupPerformance/wp.base_TargetMapInclList.properties"
PA_IWidget_Wrapper
PA_Impersonation
PA_MosoftExchange2010
Quickr_Document_Picker
EOT
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh disable-portal-light-startup-performance -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh enable-portal-light-startup-performance -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
```

### Step-Up and Remember me

Remember Me allows the login portlet to store a cookie in the user's browser with the username of the last time the user successfully logged in. Step-Up authentication also allows the cookie to store the user's password in a encrypted format.

**Server: wp85-1**

Generate random password

```
export randstrng=`< /dev/urandom tr -dc _A-Z-a-z-0-9 | head -c${1:-32};echo;`
```

Enable Step-Up and Remember Me cookies

```
cat << EOF | su - was -s /bin/sh -c "tee -a /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
enable_rememberme=true
sua_user=suaUser
sua_serversecret_password=$randstrng
EOF

su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties=/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties enable-stepup-authentication -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
```

### Web Application Integrator for IBM WebSphere Portal \*\*\*TO BE WRITTEN\*\*\*

https://greenhouse.lotus.com/plugins/plugincatalog.nsf/assetDetails.xsp?action=editDocument&documentId=31AC15EF8BF546DF85257700005C50BE

### IBM Script Portlet for WebSphere Portal (requires Portal CF05 installed)

Script Portlet allows a developer to create portlets in scripting languages such as Javascript, and seems to be the new popular kid in the class. So here's how to install it.

Download [Script Portlet](https://greenhouse.lotus.com/plugins/plugincatalog.nsf/assetDetails.xsp?action=editDocument&documentId=DDB5C467D991413285257C67002476E0) from IBM Greenhouse, unpack it, and put the PAA packages in **/net/files/install/srv/wp/script_portlet**.

**Server: wp85-1**

First install the PAA packages

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh \
install-paa -DPAALocation=/net/files/srv/install/wp/script_portlet/scriptportlet-app-1.3.0.paa -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
```

The deploy it to the Portal

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh deploy-paa -DappName=scriptportlet-app -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
```

Ensure that its not disabled by the Portal Light Mode

```
echo scriptportlet >> /opt/IBM/WebSphere/wp_profile/PortalServer/config/StartupPerformance/wp.base_TargetMapExclList.properties
```

### [Content as a Service](https://docs.google.com/document/d/1XUZw2wvlMNEtSt-OxQYu5w77ceWI0OiVCRFksp70Q7s/edit#heading=h.ifhst1t6u084)

### Outbound HTTP Connections, and Ajax Proxy

Ref:  [Outbound HTTP connection](https://www-01.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/mp/dev-portlet/outbound_http.dita?lang=en)

The Ajax proxy is used to access internal web sites through but through Portal. This allows you to have users authenticate with Portal, and using LTPA SSO to connect to a WAS or Domino HTTP server as an authenticated user.

**Server: wp85-1**

Import the Ajax Proxy configuration default configuration - only use this for reference environments, and don't check in this configuration on production environments

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasUserid=wasadmin -DWasPassword=passw0rd -DPortalAdminId=wpsadmin -DPortalAdminPwd=passw0rd checkin-wp-proxy-config -DProxyConfigFileName=/opt/IBM/WebSphere/wp_profile/config/cells/wp85-1Cell01/applications/AJAX\ Proxy\ Configuration.ear/deployments/AJAX\ Proxy\ Configuration/wp.proxy.config.war/WEB-INF/proxy-config.xml"
```

Create a new proxy endpoint definition

```
cat > /tmp/snoop-outbound-http-connection-config.xml << EOF
<?xml version="1.0" encoding="UTF-8"?>
<proxy-rules xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.ibm.com/xmlns/prod/sw/http/outbound/proxy-config/2.0">
    <mapping contextpath="/snoop" name="snoop" url="https://was85.example.com/snoop/*"/>
    <policy active="true" basic-auth-support="true" name="snoop" url="https://was85.example.com/snoop/*">
        <actions>
            <method>GET</method>
            <method>POST</method>
            <method>PUT</method>
        </actions>
        <headers>
            <header>User-Agent</header>
            <header>Accept-Language</header>
            <header>Authorization*</header>
            <header>Content*</header>
            <header>Cache*</header>
        </headers>
        <meta-data>
            <name>forward-http-errors</name>
            <value>true</value>
        </meta-data>
        <meta-data>
            <name>unsigned_ssl_certificate_support</name>
            <value>true</value>
        </meta-data>
    </policy>
</proxy-rules>
EOF
```

Import the endpoint definition into Portal

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasUserid=wasadmin -DWasPassword=$WASADMPWD -DPortalAdminId=wpsadmin -DPortalAdminPwd=$WPSADMPWD create-outbound-http-connection-config -DConfigFileName=/tmp/snoop-outbound-http-connection-config.xml"
```

Check that the configuration was imported into Portal

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasUserid=wasadmin -DWasPassword=$WASADMPWD -DPortalAdminId=wpsadmin -DPortalAdminPwd=$WPSADMPWD read-outbound-http-connection-config -DConfigFileName=/tmp/outbound-http-connection-config.xml"
cat /tmp/outbound-http-connection-config.xml
```

Should look like this

```
<?xml version="1.0" encoding="UTF-8"?>
<proxy-rules xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.ibm.com/xmlns/prod/sw/http/outbound/proxy-config/2.0">
    <variables>
        <dynamic-policy name="localhost_policy">
            <value>http://localhost:*</value>
            <value>https://localhost:*</value>
        </dynamic-policy>
    </variables>
    <mapping contextpath="/internal/path-check-service" name="wp_pathcheck_mapping" url="*">
        <policy active="true" basic-auth-support="true" name="wp_pathcheck_policy" url="{$localhost_policy}">
            <actions>
                <method>GET</method>
            </actions>
            <cookie-rule name="cookie-rule_1454418617750.-7175">
                <cookie>LtpaToken*</cookie>
                <scope>user</scope>
                <handling>passthru</handling>
            </cookie-rule>
            <meta-data>
                <name>hpaa.authtype</name>
                <value>subject</value>
            </meta-data>
            <meta-data>
                <name>socket-timeout</name>
                <value>300000</value>
            </meta-data>
            <meta-data>
                <name>forward-http-errors</name>
                <value>true</value>
            </meta-data>
        </policy>
    </mapping>
    <mapping contextpath="/snoop" name="snoop" url="https://was85.example.com/snoop/*"/>
    <policy active="true" basic-auth-support="true" name="snoop" url="https://snoop.example.com/snoop/*">
        <actions>
            <method>POST</method>
            <method>GET</method>
            <method>PUT</method>
        </actions>
        <headers>
            <header>Accept-Language</header>
            <header>User-Agent</header>
            <header>Authorization*</header>
            <header>Cache*</header>
            <header>Content*</header>
        </headers>
        <meta-data>
            <name>unsigned_ssl_certificate_support</name>
            <value>true</value>
        </meta-data>
        <meta-data>
            <name>forward-http-errors</name>
            <value>true</value>
        </meta-data>
    </policy>
</proxy-rules>
```

You can now access the Snoop on https://wp85.example.com/wps/proxy/https/was85.example.com/snoop/.

To update the endpoint definition, you just create a new, or update the existing /tmp/idp-outbound-http-connection-config.xml. Just make sure to use the correct "name" attribute value. And then update by running.

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasUserid=wasadmin -DWasPassword=$WASADMPWD -DPortalAdminId=wpsadmin -DPortalAdminPwd=$WPSADMPWD update-outbound-http-connection-config -DConfigFileName=/tmp/snoop-outbound-http-connection-config.xml"
```

And if you want delete the definition, then just run.

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasUserid=wasadmin -DWasPassword=$WASADMPWD -DPortalAdminId=wpsadmin -DPortalAdminPwd=$WPSADMPWD delete-outbound-http-connection-config -DConfigFileName=/tmp/snoop-outbound-http-connection-config.xml"
```

And it will remove the context mapping, and policy elements in the XML file

You can also clear the entire proxy configuration with.

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasUserid=wasadmin -DWasPassword=$WASADMPWD -DPortalAdminId=wpsadmin -DPortalAdminPwd=$WPSADMPWD clean-outbound-http-connection-config -DOutboundProfileType=global"
```

But don't do this as it removes the default configuration as well.

You can also see the proxy configuration doing a full export of the portal configuration

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/PortalServer/bin/xmlaccess.sh -url http://localhost:10039/wps/config -user wpsadmin -password $WPSADMPWD -in /opt/IBM/WebSphere/PortalServer/doc/xml-samples/Export.xml -out /tmp/Export-out.xml"
```

Find in the bottom of /tmp/Export-out.xml the element \<proxy-config action="update" type="global"\>. You can copy the content of the CDATA\[...\] into a CDATA Base64 decoder (such as "base64 --decode"), and it should show

```
echo PHByb3h5LXJ1bGVzIHhtbG5zOnhzaT0iaHR0cDovL3d3dy53My5vcmcvMjAwMS9YTUxTY2hlbWEtaW5zdGFuY2UiIHhzaTpub05hbWVzcGFjZVNjaGVtYUxvY2F0aW9uPSJodHRwOi8vd3d3LmlibS5jb20veG1sbnMvcHJvZC9zdy9odHRwL291dGJvdW5kL3Byb3h5LWNvbmZpZy8yLjAiPgogICAgPHZhcmlhYmxlcz4KICAgICAgICA8ZHluYW1pYy1wb2xpY3kgbmFtZT0ibG9jYWxob3N0X3BvbGljeSI+CiAgICAgICAgICAgIDx2YWx1ZT5odHRwOi8vbG9jYWxob3N0Oio8L3ZhbHVlPgogICAgICAgICAgICA8dmFsdWU+aHR0cHM6Ly9sb2NhbGhvc3Q6KjwvdmFsdWU+CiAgICAgICAgPC9keW5hbWljLXBvbGljeT4KICAgIDwvdmFyaWFibGVzPgogICAgPG1hcHBpbmcgY29udGV4dHBhdGg9Ii9pbnRlcm5hbC9wYXRoLWNoZWNrLXNlcnZpY2UiIG5hbWU9IndwX3BhdGhjaGVja19tYXBwaW5nIiB1cmw9IioiPgogICAgICAgIDxwb2xpY3kgYWN0aXZlPSJ0cnVlIiBiYXNpYy1hdXRoLXN1cHBvcnQ9InRydWUiIG5hbWU9IndwX3BhdGhjaGVja19wb2xpY3kiIHVybD0ieyRsb2NhbGhvc3RfcG9saWN5fSI+CiAgICAgICAgICAgIDxhY3Rpb25zPgogICAgICAgICAgICAgICAgPG1ldGhvZD5HRVQ8L21ldGhvZD4KICAgICAgICAgICAgPC9hY3Rpb25zPgogICAgICAgICAgICA8Y29va2llLXJ1bGUgbmFtZT0iY29va2llLXJ1bGVfMTQ1NDQxODYxNzc1MC4tNzE3NSI+CiAgICAgICAgICAgICAgICA8Y29va2llPkx0cGFUb2tlbio8L2Nvb2tpZT4KICAgICAgICAgICAgICAgIDxzY29wZT51c2VyPC9zY29wZT4KICAgICAgICAgICAgICAgIDxoYW5kbGluZz5wYXNzdGhydTwvaGFuZGxpbmc+CiAgICAgICAgICAgIDwvY29va2llLXJ1bGU+CiAgICAgICAgICAgIDxtZXRhLWRhdGE+CiAgICAgICAgICAgICAgICA8bmFtZT5ocGFhLmF1dGh0eXBlPC9uYW1lPgogICAgICAgICAgICAgICAgPHZhbHVlPnN1YmplY3Q8L3ZhbHVlPgogICAgICAgICAgICA8L21ldGEtZGF0YT4KICAgICAgICAgICAgPG1ldGEtZGF0YT4KICAgICAgICAgICAgICAgIDxuYW1lPnNvY2tldC10aW1lb3V0PC9uYW1lPgogICAgICAgICAgICAgICAgPHZhbHVlPjMwMDAwMDwvdmFsdWU+CiAgICAgICAgICAgIDwvbWV0YS1kYXRhPgogICAgICAgICAgICA8bWV0YS1kYXRhPgogICAgICAgICAgICAgICAgPG5hbWU+Zm9yd2FyZC1odHRwLWVycm9yczwvbmFtZT4KICAgICAgICAgICAgICAgIDx2YWx1ZT50cnVlPC92YWx1ZT4KICAgICAgICAgICAgPC9tZXRhLWRhdGE+CiAgICAgICAgPC9wb2xpY3k+CiAgICA8L21hcHBpbmc+CiAgICA8bWFwcGluZyBjb250ZXh0cGF0aD0iL2lkcCIgbmFtZT0iaWRwIiB1cmw9Imh0dHBzOi8vaWRwLmV4YW1wbGUuY29tL3NpbXBsZXNhbWwvKiIvPgogICAgPHBvbGljeSBhY3RpdmU9InRydWUiIGJhc2ljLWF1dGgtc3VwcG9ydD0idHJ1ZSIgbmFtZT0iaWRwIiB1cmw9Imh0dHBzOi8vaWRwLmV4YW1wbGUuY29tL3NpbXBsZXNhbWwvKiI+CiAgICAgICAgPGFjdGlvbnM+CiAgICAgICAgICAgIDxtZXRob2Q+UE9TVDwvbWV0aG9kPgogICAgICAgICAgICA8bWV0aG9kPkdFVDwvbWV0aG9kPgogICAgICAgICAgICA8bWV0aG9kPlBVVDwvbWV0aG9kPgogICAgICAgIDwvYWN0aW9ucz4KICAgICAgICA8aGVhZGVycz4KICAgICAgICAgICAgPGhlYWRlcj5BY2NlcHQtTGFuZ3VhZ2U8L2hlYWRlcj4KICAgICAgICAgICAgPGhlYWRlcj5Vc2VyLUFnZW50PC9oZWFkZXI+CiAgICAgICAgICAgIDxoZWFkZXI+QXV0aG9yaXphdGlvbio8L2hlYWRlcj4KICAgICAgICAgICAgPGhlYWRlcj5DYWNoZSo8L2hlYWRlcj4KICAgICAgICAgICAgPGhlYWRlcj5Db250ZW50KjwvaGVhZGVyPgogICAgICAgIDwvaGVhZGVycz4KICAgICAgICA8bWV0YS1kYXRhPgogICAgICAgICAgICA8bmFtZT51bnNpZ25lZF9zc2xfY2VydGlmaWNhdGVfc3VwcG9ydDwvbmFtZT4KICAgICAgICAgICAgPHZhbHVlPnRydWU8L3ZhbHVlPgogICAgICAgIDwvbWV0YS1kYXRhPgogICAgICAgIDxtZXRhLWRhdGE+CiAgICAgICAgICAgIDxuYW1lPmZvcndhcmQtaHR0cC1lcnJvcnM8L25hbWU+CiAgICAgICAgICAgIDx2YWx1ZT50cnVlPC92YWx1ZT4KICAgICAgICA8L21ldGEtZGF0YT4KICAgIDwvcG9saWN5Pgo8L3Byb3h5LXJ1bGVzPg== | base64 --decode
<proxy-rules xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.ibm.com/xmlns/prod/sw/http/outbound/proxy-config/2.0">
    <variables>
        <dynamic-policy name="localhost_policy">
            <value>http://localhost:*</value>
            <value>https://localhost:*</value>
        </dynamic-policy>
    </variables>
    <mapping contextpath="/internal/path-check-service" name="wp_pathcheck_mapping" url="*">
        <policy active="true" basic-auth-support="true" name="wp_pathcheck_policy" url="{$localhost_policy}">
            <actions>
                <method>GET</method>
            </actions>
            <cookie-rule name="cookie-rule_1454418617750.-7175">
                <cookie>LtpaToken*</cookie>
                <scope>user</scope>
                <handling>passthru</handling>
            </cookie-rule>
            <meta-data>
                <name>hpaa.authtype</name>
                <value>subject</value>
            </meta-data>
            <meta-data>
                <name>socket-timeout</name>
                <value>300000</value>
            </meta-data>
            <meta-data>
                <name>forward-http-errors</name>
                <value>true</value>
            </meta-data>
        </policy>
    </mapping>
    <mapping contextpath="/snoop" name="snoop" url="https://was85.example.com/snoop/*"/>
    <policy active="true" basic-auth-support="true" name="snoop" url="https://was85.example.com/snoop/*">
        <actions>
            <method>POST</method>
            <method>GET</method>
            <method>PUT</method>
        </actions>
        <headers>
            <header>Accept-Language</header>
            <header>User-Agent</header>
            <header>Authorization*</header>
            <header>Cache*</header>
            <header>Content*</header>
        </headers>
        <meta-data>
            <name>unsigned_ssl_certificate_support</name>
            <value>true</value>
        </meta-data>
        <meta-data>
            <name>forward-http-errors</name>
            <value>true</value>
        </meta-data>
    </policy>
</proxy-rules>
```

### Creating context mapping for Ajax Proxy

(Many thanks to Alexander Pahl from IBM L2 support, and *an unnamed developer* in L3 support for helping me with this).

This howto will set up a reverse proxy mapping, so that a WAS application on a remote WAS server can be accesses through Portal with the following URL, https://portal.example.com/wps/my/app

This servlet can manage multiple endpoints. The servlets own context mapping is /wps/my, and each proxy definition is defined under that, i.e. /wps/my/app

**Server: developer workstation**

#### Prepare wp.zproxy.ear file

Download [wp.zproxy.zip](https://drive.google.com/file/d/0Bwr-f08EvgXTSkJLcmo2by14Q28/view?usp=sharing) to **/net/files/srv/install/wp/wp.zproxy**

Customize the servlet by modifying the following files according to your needs:

- application.xml - Set display-name, content-root (if needed)
- web.xml - Change display-name, and url-pattern (if needed)
- proxy-config.xml - This is really the meat of it, and the file that you have to update each time you add more remote servers, that you want to map to. Please refer to "[XML format for outbound HTTP connection configuration settings](http://www.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/mp/dev-portlet/outbhttp_cfg_xml.html)" for how to configure this file)

Copy the files into the EAR file in the respective paths

- wp.zproxy.ear/META-INF/application.xml
- wp.zproxy.ear/wp.zproxy.war/WEB-INF/web.xml
- wp.zproxy.ear/wp.zproxy.war/WEB-INF/proxy-config.xml

**Server: wp85-1**

#### Start deployment manager

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init start
```

**Server: wp85-1, wp85-2**

#### Start nodeagents, and servers

```
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init start
/etc/init.d/${HOSTNAME}-C-Node01-WebSphere_Portal_was.init start
```

**Server:**

#### Install, and start application

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/install-wp.zproxy.ear.py"
print 'installing, and mapping application to all clusters, and web servers'
mapModulesToServersList = []
mapModulesToServers = ''
cell = AdminControl.getCell()
nodeNames = AdminTask.listNodes().splitlines()

serverClusters = AdminConfig.list('ServerCluster', AdminConfig.getid( '/Cell:' + cell + '/')).splitlines()
for serverCluster in serverClusters:
  serverClusterName = AdminConfig.showAttribute(serverCluster, 'name')
  mapModulesToServersList.append('WebSphere:cell=' + cell + ',cluster=' + serverClusterName)

for nodeName in nodeNames:
  webServers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + nodeName + ']').splitlines()
  for webServer in webServers:
    webServerName = AdminConfig.showAttribute(webServer, 'name')
    mapModulesToServersList.append('WebSphere:cell=' + cell + ',node=' + nodeName + ',server=' + webServerName)

for x in range(len(mapModulesToServersList)):
  mapModulesToServers += mapModulesToServersList[x]
  y = len(mapModulesToServersList) - x
  if ( y > 1 ):
    mapModulesToServers += '+'

result = AdminApp.install('/net/files/srv/install/wp/wp.zproxy/wp.zproxy.ear', '[ -appname "AJAX Proxy Servlet for Context Mapping" -MapModulesToServers [[ "AJAX Proxy Servlet for Context Mapping" wp.zproxy.war,WEB-INF/web.xml ' + mapModulesToServers + ' ]]]' )

print '+++ saving configuration +++'
result = AdminConfig.save()

print 'allow access to proxy endpoints to authenticated users'
result = AdminApp.edit('AJAX Proxy Servlet for Context Mapping', '[ -MapRolesToUsers [[ "Allowed Proxy Users" AppDeploymentOption.No AppDeploymentOption.Yes "" "" AppDeploymentOption.No "" "" ]]]' ) 

print '+++ saving configuration +++'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node

for nodeName in nodeNames:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + nodeName + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    generator = AdminControl.completeObjectName('type=PluginCfgGenerator,*')
    print "Generating plugin-cfg.xml for " + webserverName + " on " + nodeName
    result = AdminControl.invoke(generator, 'generate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell +  ' ' + nodeName + ' ' + webserverName + ' false')
    print "Propagating plugin-cfg.xml for " + webserverName + " on " + nodeName
    result = AdminControl.invoke(generator, 'propagate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + nodeName + ' ' + webserverName)
    print "Propagating keyring for " + webserverName + " on " + nodeName
    result = AdminControl.invoke(generator, 'propagateKeyring', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + nodeName + ' ' + webserverName)
    webserverCON = AdminControl.completeObjectName('type=WebServer,*')
    print "Stopping " + webserverName + " on " + nodeName
    result = AdminControl.invoke(webserverCON, 'stop', '[' + cell + ' ' + nodeName + ' ' + webserverName + ']')
    print "Starting " + webserverName + " on " + nodeName
    result = AdminControl.invoke(webserverCON, 'start', '[' + cell + ' ' + nodeName + ' ' + webserverName + ']')

print 'starting "AJAX Proxy Servlet for Context Mapping"'
applicationManagers=AdminControl.queryNames('type=ApplicationManager,process=*,*').splitlines()
for applicationManager in applicationManagers:
  result = AdminControl.invoke(applicationManager, 'startApplication','"AJAX Proxy Servlet for Context Mapping"')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/install-wp.zproxy.ear.py"
```

**Server:**

#### Import the endpoint definition into Portal

Ref "[Creating an outbound HTTP connection configuration profile](http://www.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/mp/dev-portlet/outbhttp_cfg_tsk_create.html)"

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasUserid=wasadmin -DWasPassword=passw0rd -DPortalAdminId=wpsadmin -DPortalAdminPwd=passw0rd create-outbound-http-connection-config -DConfigFileName=/net/files/srv/install/wp/wp.zproxy/outbound-http-connection-config.xml"
```

**Server:**

#### Check that the configuration was imported into Portal

Ref "[Reading an outbound HTTP connection configuration profile](http://www.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/mp/dev-portlet/outbhttp_cfg_tsk_read.html)"

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasUserid=wasadmin -DWasPassword=passw0rd -DPortalAdminId=wpsadmin -DPortalAdminPwd=passw0rd read-outbound-http-connection-config -DConfigFileName=/tmp/outbound-http-connection-config.xml"
cat /tmp/outbound-http-connection-config.xml
```

**Server:**

#### Updating proxy configuration in case of some configuration change

Export the data as above. Change the XML file, and update as below

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasUserid=wasadmin -DWasPassword=passw0rd -DPortalAdminId=wpsadmin -DPortalAdminPwd=passw0rd update-outbound-http-connection-config -DConfigFileName=/tmp/outbound-http-connection-config.xml"
```

If you change any meta data, such as connection timeout, then you have to restart portal afterwards to make the change take effect

### Allow users with special characters to log in

**Server: wp85-1**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/enable_special_chars_in_username.py"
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
setResourceEnvironmentProviderProperty('/ResourceEnvironmentProvider/WP ValidationService/', 'user.UNIQUEID.extra_chars', '-._@')
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/enable_special_chars_in_username.py -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
```

### Creating Vertical Servers

**Server: wp85-1**

Create a new WebSphere_Portal_1 on each node

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/createVerticalServers.py"
managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  print 'iterating through all servers in node ' + managedNodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    serverClusterName = AdminConfig.showAttribute(server, 'clusterName')
    if serverName == 'WebSphere_Portal':
      print 'creating new server ' + managedNodeName + '/' + serverName + '_1'
      result = AdminTask.createClusterMember('[-clusterName PortalCluster -memberConfig [-memberNode ' + managedNodeName + ' -memberName ' + serverName + '_1 -memberWeight 2 -genUniquePorts true -replicatorEntry false]]')
      serverId = AdminConfig.getid('/Node:' + managedNodeName + '/Server:' + serverName + '_1')
      dynamicCache = AdminConfig.list('DynamicCache', serverId)
      print 'modifying dynamic cache ' + dynamicCache
      result = AdminConfig.modify(dynamicCache, [['enableCacheReplication', 'true'], ['replicationType', 'NONE'], ['enable', 'true'], ['cacheSize', '3000']])
      print 'creating DRSSettings for cacheReplication on dynamic cache ' + dynamicCache
      result = AdminConfig.create('DRSSettings', dynamicCache, [['messageBrokerDomainName', serverClusterName ]])

print '*** saving configuration ***'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/createVerticalServers.py"
```

**Server: wp85-1**

The default ports for the new WebSphere_Portal_1 server is:

BOOTSTRAP_ADDRESS                                         10052

SOAP_CONNECTOR_ADDRESS                                 10053

ORB_LISTENER_ADDRESS                                 10054

SAS_SSL_SERVERAUTH_LISTENER_ADDRESS         10055

CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS         10056

CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS         10057

WC_adminhost                                                 10058

WC_defaulthost                                                 10059

DCS_UNICAST_ADDRESS                                         10060

WC_adminhost_secure                                         10061

WC_defaulthost_secure                                         10062

SIP_DEFAULTHOST                                                 10063

SIP_DEFAULTHOST_SECURE                                 10064

OVERLAY_UDP_LISTENER_ADDRESS                         10065

OVERLAY_TCP_LISTENER_ADDRESS                         10066

IPC_CONNECTOR_ADDRESS                                 10067

SIB_ENDPOINT_ADDRESS                                 10068

SIB_ENDPOINT_SECURE_ADDRESS                         10069

SIB_MQ_ENDPOINT_ADDRESS                                 10070

SIB_MQ_ENDPOINT_SECURE_ADDRESS                 10071

But let's say you want to define your own ports such as using the ports from WebSphere_Portal plus 100, then create a ports file.

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/WebSphere_Portal_1_ports.props"
BOOTSTRAP_ADDRESS=10132
SOAP_CONNECTOR_ADDRESS=10133
ORB_LISTENER_ADDRESS=10134
SAS_SSL_SERVERAUTH_LISTENER_ADDRESS=10135
CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS=10136
CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS=10137
WC_adminhost=10138
WC_defaulthost=10139
DCS_UNICAST_ADDRESS=10140
WC_adminhost_secure=10141
WC_defaulthost_secure=10142
SIP_DEFAULTHOST=10143
SIP_DEFAULTHOST_SECURE=10144
OVERLAY_UDP_LISTENER_ADDRESS=10145
OVERLAY_TCP_LISTENER_ADDRESS=10146
IPC_CONNECTOR_ADDRESS=10147
SIB_ENDPOINT_ADDRESS=10148
SIB_ENDPOINT_SECURE_ADDRESS=10149
SIB_MQ_ENDPOINT_ADDRESS=10150
SIB_MQ_ENDPOINT_SECURE_ADDRESS=10151
EOF
```

And run the CE task to modify ports

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh modify-ports-by-portsfile -DModifyPortsServer=WebSphere_Portal_1 -DPortsFile=/tmp/WebSphere_Portal_1_ports.props -DWasPassword=passw0rd -DPortalAdminPwd=passw0rd"
```

**Server: wp85-1**

The above CE task will update the ports, but not update the hostAliases for the default_host virtual host. So to do that run this script.

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/change_hostaliases.py"
# define new default host ports
WC_defaulthost='10139'
WC_defaulthost_secure='10142'

cell = AdminControl.getCell()
createDefaultHostPort = 'true'
createDefaultHostSecurePort = 'true'
hostAliases = AdminConfig.list('HostAlias', AdminConfig.getid( '/Cell:' + cell + '/VirtualHost:default_host/')).splitlines()
for hostAlias in hostAliases:
  hostAliasPort = AdminConfig.showAttribute(hostAlias, 'port')
  if hostAliasPort == '10059' or hostAliasPort == '10062':
    print 'deleting old default_host host alias port ' + hostAliasPort
    result = AdminConfig.remove(hostAlias)
  if hostAliasPort == WC_defaulthost:
    print 'found existing default_host host alias port ' + WC_defaulthost
    createDefaultHostPort = 'false'
  if hostAliasPort == WC_defaulthost_secure:
    print 'found existing default_host host alias port ' + WC_defaulthost
    createDefaultHostSecurePort = 'false'

if createDefaultHostPort == 'true':
  print 'creating default_host host alias port ' + WC_defaulthost
  result = AdminConfig.create('HostAlias', AdminConfig.getid('/Cell:' + cell + '/VirtualHost:default_host/'), '[[port ' + WC_defaulthost + '] [hostname "*"]]')

if createDefaultHostSecurePort == 'true':
  print 'creating default_host host alias port ' + WC_defaulthost_secure
  result = AdminConfig.create('HostAlias', AdminConfig.getid('/Cell:' + cell + '/VirtualHost:default_host/'), '[[port ' + WC_defaulthost_secure + '] [hostname "*"]]')

print '*** saving configuration ***'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/change_hostaliases.py"
```

**Server: wp85-1, wp85-2**

Clean up the server-scoped resources, caches, and resource providers

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh cluster-node-config-vertical-cluster-setup -DServerName=WebSphere_Portal_1 -DWasPassword=passw0rd -DPortalAdminPwd=passw0rd"
```

**Server: wp85-1**

Update jcr.binaryValueFileDir with a unique path for the vertical server

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/update_jcrBinaryValueFileDir.py"
cell = AdminControl.getCell()
managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  print 'iterating through all servers in node ' + managedNodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    if serverName == 'WebSphere_Portal_1':
      print '-iterating through all resource environment providers in server ' + serverName
      resourceEnvironmentProviders = AdminConfig.list('ResourceEnvironmentProvider', AdminConfig.getid('/Cell:' + cell + '/Node:' + managedNodeName + '/Server:' + serverName + '/')).splitlines()
      for resourceEnvironmentProvider in resourceEnvironmentProviders:
        resourceEnvironmentProviderName = AdminConfig.showAttribute(resourceEnvironmentProvider, 'name')
        if resourceEnvironmentProviderName == 'JCR ConfigService PortalContent':
          print '--iterating through all custom properties in resource environment provider ' + resourceEnvironmentProviderName
          resourceEnvironmentProviderPropertySet = AdminConfig.showAttribute(resourceEnvironmentProvider, 'propertySet')
          j2EEResourceProperty = AdminConfig.list('J2EEResourceProperty', resourceEnvironmentProviderPropertySet) 
          j2EEResourcePropertyName = AdminConfig.showAttribute(j2EEResourceProperty, 'name')
          if j2EEResourcePropertyName == 'jcr.binaryValueFileDir':
            print '---setting custom properties jcr.binaryValueFileDir to /opt/IBM/WebSphere/wp_profile/PortalServer/jcr/binaryValues_1'
            result = AdminConfig.modify(j2EEResourceProperty, [['value', '/opt/IBM/WebSphere/wp_profile/PortalServer/jcr/binaryValues_1']])

print '*** saving configuration ***'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/update_jcrBinaryValueFileDir.py"
```

**Server: wp85-1**

Ripplestart clusters

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/clustersRippleStart.py"
cell = AdminControl.getCell()
serverClusters = AdminConfig.list('ServerCluster').splitlines()
for serverCluster in serverClusters:
  clusterName = AdminConfig.showAttribute(serverCluster, 'name')
  print 'performing ripple start of cluster: ' + clusterName
  clusterCompleteObjectName = AdminControl.completeObjectName('cell=' + cell + ',type=Cluster,name=' + clusterName + ',*')
  result = AdminControl.invoke(clusterCompleteObjectName, 'rippleStart')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/clustersRippleStart.py"
```

**Server: wp85-1**

Propagate changes to cluster to the IHS'es

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/syncAllWebservers.py"
cell = AdminControl.getCell()
nodeNames = AdminTask.listNodes().splitlines()
for nodeName in nodeNames:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + nodeName + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    generator = AdminControl.completeObjectName('type=PluginCfgGenerator,*')
    print 'Generating plugin-cfg.xml for ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(generator, 'generate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell +  ' ' + nodeName + ' ' + webserverName + ' false')
    print 'Propagating plugin-cfg.xml for ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(generator, 'propagate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + nodeName + ' ' + webserverName)
    print 'Propagating keyring for ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(generator, 'propagateKeyring', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + nodeName + ' ' + webserverName)
    webserverCON = AdminControl.completeObjectName('type=WebServer,*')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/syncAllWebservers.py"
```

**Server: wp85-1, wp85-2**

Create SysV scripts

```
/opt/IBM/WebSphere/AppServer/bin/wasservice.sh \
-add ${HOSTNAME}-C-Node01-WebSphere_Portal_1 \
-serverName WebSphere_Portal_1 \
-profilePath /opt/IBM/WebSphere/wp_profile \
-userid was \
-wasHome /opt/IBM/WebSphere/AppServer \
-stopArgs "-username wasadmin -password passw0rd"
```

If you DON’T want the WAS servers to start at boot then run:

```
chkconfig ${HOSTNAME}-C-Node01-WebSphere_Portal_1_was.init off
```

**Server: wp85-1, wp85-2**

The su command in the WAS SysV scripts is still broken

```
sed -i 's|su -c "\\"${startCmd}\\" \\"${SERVERNAME}\\" ${STARTARGS} $@" ${RUNASUSER}|su - ${RUNASUSER} -s /bin/sh -c "\\"${startCmd}\\" \\"${SERVERNAME}\\" ${STARTARGS} $@"|' /etc/init.d/*_was.init
sed -i 's|su -c "\\"${stopCmd}\\" \\"${SERVERNAME}\\" ${STOPARGS} $@" ${RUNASUSER}|su - ${RUNASUSER} -s /bin/sh -c "\\"${stopCmd}\\" \\"${SERVERNAME}\\" ${STOPARGS} $@"|' /etc/init.d/*_was.init
```

## Troubleshooting tools

### [IBM Health Center](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.h7tqtxw9s7f)

### [Performance Monitoring Infrastructure (PMI)](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.ufugrs141e9)

### [Application Response Measurement (ARM)](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.qpua78dmgcwt)

### [PerfServlet](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.mgnntqet769o)

### [Dynamic Cache Monitor](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.bymeec677taa)

### [Wsadminlib](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.xr0tkdkxjsyi)

### IBM Portal Log Analyzer

The IBM Portal Log Analyzer is a tool designed to help users of IBM's WebSphere Portal product troubleshoot issues with ConfigEngine and JVM startup failures, and can be downloaded from [IBM Greenhouse](https://greenhouse.lotus.com/plugins/plugincatalog.nsf/assetDetails.xsp?action=editDocument&documentId=C7AB4C82F17EC6228525790B006F6D43)

### IBM WebSphere Portal 8.5 Cache Viewer

Download [Cache Viewer](https://greenhouse.lotus.com/plugins/plugincatalog.nsf/assetDetails.xsp?action=editDocument&documentId=81637C45380C3B4E85257CEB00451825) from IBM Greenhouse, unpack it, and put the PAA packages in **/net/files/srv/install/wp/CacheViewer**.

**Server: wp85-1**

First install the PAA packages

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh install-paa -DPAALocation=/net/files/srv/install/wp/CacheViewer/CacheViewer.paa -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
```

The deploy it to the Portal

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh deploy-paa -DappName=CacheViewer -DPortalAdminPwd=passw0rd -DWasPassword=passw0rd"
```

Ensure that its not disabled by the Portal Light Mode

```
echo CacheViewer>> /opt/IBM/WebSphere/wp_profile/PortalServer/config/StartupPerformance/wp.base_TargetMapExclList.properties
```

The CacheViewer portlet can be found under

WebSphere Portal Administration \> Portal Analysis \> Cache Viewer

### IBM Log Viewer Portlet for WebSphere Portal

Download [Log Viewer portlet](https://greenhouse.lotus.com/plugins/plugincatalog.nsf/assetDetails.xsp?action=editDocument&documentId=41CEBFC3D22901E185257D04004F03A2) ZIP filefrom IBM Greenhouse, unpack it in **/net/files/install/srv/wp/logviewer.portlet.ear**.

**Server: wp85-1**

Install Log Viewer Portlet EAR

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/installLogViewerPortletEar.py"
logViewerPortletEarFile = '/net/files/srv/install/wp/logviewer.portlet.ear/binaries/logviewer.portlet.ear'
wpsadminDn = 'uid=wpsadmin,ou=users,o=example'
wpsadminUid = 'wpsadmin'
wpsadminsDn = 'cn=wpsadmins,ou=groups,o=example'
wpsadminsCn = 'wpsadmins'
wpsusersDn = 'cn=wpsusers,ou=groups,o=example'
wpsusersCn = 'wpsusers'

cell = AdminControl.getCell()
print 'install logviewer.portlet to PortalCluster, and webservers'
mapModulesToServer = 'WebSphere:cell=' + cell + ',cluster=PortalCluster'
unmanagedNodeNames = AdminTask.listUnmanagedNodes().splitlines()
for unmanagedNodeName in unmanagedNodeNames:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + unmanagedNodeName + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    mapModulesToServer = mapModulesToServer + '+WebSphere:cell=' + cell + ',node=' + unmanagedNodeName + ',server=' + webserverName

# All the additional switches below should be set by default, so no need to define them explicitly
# -nopreCompileJSPs -distributeApp -nouseMetaDataFromBinary -nodeployejb -createMBeansForResources -noreloadEnabled -nodeployws -validateinstall warn -processEmbeddedConfig -filepermission .*\.dll=755#.*\.so=755#.*\.a=755#.*\.sl=755 -noallowDispatchRemoteInclude -noallowServiceRemoteInclude -asyncRequestDispatchType DISABLED -nouseAutoLink -noenableClientModule -clientMode isolated -novalidateSchema 
result = AdminApp.install(logViewerPortletEarFile, '[ -appname logviewer.portlet -MapModulesToServers [[ "IBM Log Viewer Portlet" logviewer.portlet.war,WEB-INF/web.xml ' + mapModulesToServer + ' ][ logviewer.webservice logviewer.webservice.war,WEB-INF/web.xml ' + mapModulesToServer + ' ]]]' )

print '******* saving configuration *******'
result = AdminConfig.save()

print 'allow access to proxy endpoints to authenticated users'
realm = AdminTask.listSecurityRealms()
result = AdminApp.edit('logviewer.portlet', '[ -MapRolesToUsers [[ lvrs-user AppDeploymentOption.No AppDeploymentOption.No "" ' + wpsadminsCn + '|' + wpsusersCn + ' AppDeploymentOption.No "" group:' + realm + '/' + wpsadminsDn + '|group:' + realm + '/' + wpsusersDn + ' ][ logviewer-user AppDeploymentOption.No AppDeploymentOption.No "" ' + wpsusersCn + ' AppDeploymentOption.No "" group:' + realm + '/' + wpsusersDn  + ' ][ logviewer-admin AppDeploymentOption.No AppDeploymentOption.No ' + wpsadminUid + ' ' + wpsadminsCn + ' AppDeploymentOption.No user:' + realm + '/' + wpsadminDn + ' group:' + realm + '/' + wpsadminsDn + ' ]]]' )

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node

nodeNames = AdminTask.listNodes().splitlines()
for nodeName in nodeNames:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + nodeName + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    generator = AdminControl.completeObjectName('type=PluginCfgGenerator,*')
    print 'Generating plugin-cfg.xml for ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(generator, 'generate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell +  ' ' + nodeName + ' ' + webserverName + ' false')
    print 'Propagating plugin-cfg.xml for ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(generator, 'propagate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + nodeName + ' ' + webserverName)
    print 'Propagating keyring for ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(generator, 'propagateKeyring', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + nodeName + ' ' + webserverName)
    webserverCON = AdminControl.completeObjectName('type=WebServer,*')

managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  applicationServers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for applicationServer in applicationServers:
    applicationServerName = AdminConfig.showAttribute(applicationServer, 'name')
    if applicationServerName == 'WebSphere_Portal':
      print 'starting logviewer.portlet on ' + managedNodeName
      appManager = AdminControl.queryNames('type=ApplicationManager,process=WebSphere_Portal,*')
      result = AdminControl.invoke(appManager, 'startApplication', '[logviewer.portlet]') 
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/installLogViewerPortletEar.py"
```

**Server: wp85-1**

First set the location of the EAR file in the XMLaccess script:

```
CELLNAME=$(ls -1  /opt/IBM/WebSphere/wp_profile/config/cells/ | grep -v plugin-cfg.xml)
sed "s|\[EAR_PATH\]|/opt/IBM/WebSphere/wp_profile/installedApps/${CELLNAME}/logviewer.portlet.ear|g" /net/files/srv/install/wp/logviewer.portlet.ear/xmlaccess/deploy-logviewer.xml > /tmp/deploy-logviewer.xml
```

**Server: wp85-1**

Run the xmlaccess script to install EAR file.

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/PortalServer/bin/xmlaccess.sh \
-in /tmp/deploy-logviewer.xml \
-user wpsadmin \
-password passw0rd \
-out /tmp/deploy-logviewer-out.xml \
-url http://localhost:10039/wps/config"
```

**Server:**

Please refer to the Step 18 in the [Installing IBM Log Viewer on WebSphere Portal Server via pre-deployed EAR Installation - Step-By-Step Guide](https://www.ibm.com/developerworks/community/wikis/home?lang=en#!/wiki/IBM%20Collaboration%20Solutions%20-%20Apps%20and%20Assets/page/Installing%20IBM%20Log%20Viewer%20on%20WebSphere%20Portal%20Server%20via%20pre-deployed%20EAR%20Installation%20-%20Step-By-Step%20Guide) for how to set up a page, and

# Updating environment

## [Update latest Installation Manager](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.upeivgk08ekj)

*WARNING! I'm not able to install WP8500CF5 with 1.8.2.0 - The filesystems just becomes unwritable during the installation, and I end up with hundreds of lost files in lost+found. There was no problem with CF01 to CF04.*

## [Updating WebSphere Application Server components](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.l26pghvgel0q)

WAS components cannot be updated while any servers run on the server being updated. However you don’t have to stop the entire cluster, but should only bring down one server, and then start up the servers after the FP installation have completed.

**Point about profile location**

The only step that differs from installing a WAS fixpack in a normal WAS compared to installing a WAS fixpack on a Portal is the application server profile location. On a normal WAS the default location is **/opt/IBM/WebSphere/AppServer/profiles/AppSrv01**, and for WebSphere Portal its **/opt/IBM/WebSphere/wp_profile**. So just run the following step *before starting any JVMs!*

**wp85-1 wp85-2**

#### Ensure that application server profiles are owned my was:was

```
chown -R was:was /opt/IBM/WebSphere/wp_profile
```

**wp85-1 wp85-2**

#### Clean up wp_profile

```
rm -fr /opt/IBM/WebSphere/wp_profile/temp/* \
 /opt/IBM/WebSphere/wp_profile/wstemp/* \
 /opt/IBM/WebSphere/wp_profile/config/temp/*
su - was -s /bin/sh -c /opt/IBM/WebSphere/wp_profile/bin/osgiCfgInit.sh
```

In regard to WebSphere Portal it's a little more complicated, and requires a lot more steps which have been documented in detail further down.

## [Updating database client](https://docs.google.com/document/d/1Y83R0zgeb-ns1zIb_eCzB23ajzjmVphChCxOim56hjw/edit#bookmark=id.g435dvukwxev)

## Updating applications

### Installing IBM WebSphere Portal 8.5.0.0 CF14

**Server: wp85-1 wp85-2**

#### Prepare wkplc\*.properties

Set a variable with the CF level

```
export CF_LEVEL=14
```

Tell bash not to store commands prefixed with space in history

```
export HISTCONTROL=ignoreboth
```

Set WAS administrator, and WebSphere Portal Server administrator password variables, because they are going to be reused a lot.

```
export WASADMUID=wasadmin
 export WASADMPWD=passw0rd
export WPSADMUID=wpsadmin
 export WPSADMPWD=passw0rd
 export BINDPWD=passw0rd

cat << EOF | su - was -s /bin/sh -c "tee /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
WasPassword=${WASADMPWD}
PortalAdminPwd=${WPSADMPWD}
EOF
```

Define DB users, and passwords used

```
export dba_ID=db2adm1
 export dba_pwd=passw0rd
export configID=db2usr1
 export config_pwd=passw0rd
export run_ID=db2run1
 export run_pwd=passw0rd

for dbdomain in {feedback,likeminds,release,community,customization,jcr}; do
 su - was -s /bin/sh -c "echo \"${dbdomain}.DbUser=$configID\" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
 su - was -s /bin/sh -c "echo \"${dbdomain}.DbPassword=$config_pwd\" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
 su - was -s /bin/sh -c "echo \"${dbdomain}.DbRuntimeUser=$run_ID\" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
 su - was -s /bin/sh -c "echo \"${dbdomain}.DbRuntimePassword=$run_pwd\" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
 su - was -s /bin/sh -c "echo \"${dbdomain}.DBA.DbUser=$dba_ID\" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
 su - was -s /bin/sh -c "echo \"${dbdomain}.DBA.DbPassword=$dba_pwd\" >> /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
done
```

Update wkplc\*.properties with passwords, and usernames

```
su - was -s /bin/sh -c '/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"'
```

**Server: wp85-1**

#### Validate that LDAP configuration properties

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh validate-federated-ldap -Dfederated.ldap.bindPassword=${BINDPWD}"
```

**Server: wp85-1, wp85-2**

#### Validate that DB configuration properties

```
su - was -s /bin/sh -c '/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh validate-database validate-database-environment'
```

**Server: wp85-1**

#### Starting dmgr node server if not started

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init start
```

**Server: wp85-1, wp85-2**

#### Starting WebSphere Portal Server node servers if not started

```
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init start && 
/etc/init.d/${HOSTNAME}-C-Node01-WebSphere_Portal_was.init start
```

**Server: wp85-1, wp85-2**

#### Update Portal Health Check prior to installing CF

```
unzip -o -d /opt/IBM/WebSphere/PortalServer /net/files/srv/install/wpcfs/8500cf${CF_LEVEL}/server/HealthCheckTool-Portal85and90.zip
```

**Server: wp85-1, wp85-2**

#### Run Health Check

```
su - was -s /bin/sh -c '/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh health-check-update'
```

**Server: wp85-1, wp85-2**

#### Correct errors found in Health Check log

```
grep ERROR $(ls -1 /opt/IBM/WebSphere/wp_profile/ConfigEngine/log/HealthCheck*log | tail -1)
```

**Server: wp85-1**

#### Disable syndication

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh disable-syndication-auto-scheduler"
```

**Server: wp85-1**

#### Disable Step-Up Authentication, and Remember Me functionality

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh disable-stepup-authentication"
```

**Server: wp85-1**

#### Disable the automatic file synchronization service for all node agents

```
cat > /tmp/disableAutomaticFileSync.py << EOF
import re
servers = AdminConfig.list('Server').splitlines()
for server in servers:
  serverType = AdminConfig.showAttribute(server, 'serverType')
  if serverType == 'NODE_AGENT':
    services = AdminConfig.list('Service', server).splitlines()
    configSyncServiceRE = re.compile('.*ConfigSynchronizationService.*')
    for service in services:
      if configSyncServiceRE.match(service):
        serverName = AdminConfig.showAttribute(server,"name")
        print "disabling file synchronization service on " + serverName
        result = AdminConfig.modify(service, '[[autoSynchEnabled "false"]]')
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/disableAutomaticFileSync.py"
```

**Server: wp85-1**

#### Disable traffic to primary WebSphere Portal Server node

```
cat > /tmp/disableTrafficToPrimaryPortal.py << EOF
cell = AdminControl.getCell()
serverClusters = AdminConfig.list('ServerCluster').splitlines()
for serverCluster in serverClusters:
  serverClusterName = AdminConfig.showAttribute(serverCluster,"name")
  clusterMembers = AdminConfig.list('ClusterMember', AdminConfig.getid( '/Cell:' + cell + '/ServerCluster:' + serverClusterName + '/')).splitlines()
  for clusterMember in clusterMembers:
    clusterMemberNodeName = AdminConfig.showAttribute(clusterMember,"nodeName")
    if clusterMemberNodeName == '${HOSTNAME}Node01':
      clusterMemberName = AdminConfig.showAttribute(clusterMember,"memberName")
      print 'disabling traffic to ' + clusterMemberName + ' on ' + clusterMemberNodeName
      result = AdminTask.updateClusterMemberWeights('[-clusterName PortalCluster -members [[' + clusterMemberNodeName + ' ' + clusterMemberName + ' 0]]]')
print "***** saving configuration *****"
result = AdminConfig.save()
EOF
su - -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/disableTrafficToPrimaryPortal.py"
```

**Server: wp85-1**

#### Disable automatic generation, propagation of plugin configuration

```
cat > /tmp/disablePluginAutomaticPropagation.py << EOF
print "disabling automatic generation, and propagation of plugin configuration"
pluginPropertiesIds = AdminConfig.list('PluginProperties').splitlines()
for pluginPropertiesId in pluginPropertiesIds:
  result = AdminConfig.modify(pluginPropertiesId, '[[PluginGeneration "MANUAL"]]')
  result = AdminConfig.modify(pluginPropertiesId, '[[PluginPropagation "MANUAL"]]')
print "***** saving configuration *****"
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/disablePluginAutomaticPropagation.py"
```

**Server: wp85-1**

#### Perform full resynchronize of node agents

```
cat > /tmp/fullSyncAllNodes.py << EOF
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  nodeCompleteObjectName = AdminControl.completeObjectName('type=NodeSync,node=' + node + ',*')
  if ( nodeCompleteObjectName != '' ):
    nodeAgentCompleteObjectName = AdminControl.completeObjectName('type=ConfigRepository,node=' + node + ',process=nodeagent,*')
    print "performing full resynchronize of " + node + ":"
    result = AdminControl.invoke(nodeCompleteObjectName, 'sync')
    result = AdminControl.invoke(nodeAgentCompleteObjectName, 'refreshRepositoryEpoch')
    result = AdminControl.invoke(cellCompleteobjectName, 'syncNode', '[' + node + ']')
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/fullSyncAllNodes.py"
```

**Server: wp85-1**

#### Regenerate, and propagate plugin configuration

```
cat > /tmp/propagatePluginCfg.py << EOF
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + node + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    generator = AdminControl.completeObjectName('type=PluginCfgGenerator,*')
    print "Generating plugin-cfg.xml for " + webserverName + " on " + node
    result = AdminControl.invoke(generator, 'generate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + node + ' ' + webserverName + ' false')
    print "Propagating plugin-cfg.xml for " + webserverName + " on " + node
    result = AdminControl.invoke(generator, 'propagate', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + node + ' ' + webserverName)
    print "Propagating keyring for " + webserverName + " on " + node
    result = AdminControl.invoke(generator, 'propagateKeyring', '/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/config ' + cell + ' ' + node + ' ' + webserverName)
    webserverCON = AdminControl.completeObjectName('type=WebServer,*')
    print "Stopping " + webserverName + " on " + node
    result = AdminControl.invoke(webserverCON, 'stop', '[' + cell + ' ' + node + ' ' + webserverName + ']')
    print "Starting " + webserverName + " on " + node
    result = AdminControl.invoke(webserverCON, 'start', '[' + cell + ' ' + node + ' ' + webserverName + ']')
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/propagatePluginCfg.py"
```

**Server: wp85-1**

#### Stopping ALL JVMs on primary node

```
/etc/init.d/${HOSTNAME}-C-Node01-WebSphere_Portal_was.init stop
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init stop
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init stop
```

**Server: wp85-1**

#### Installing CF on Primary node

```
ENCRYPTED_WASADMPWD=$(imcl encryptString $WASADMPWD)
ENCRYPTED_WPSADMPWD=$(imcl encryptString $WPSADMPWD)

imcl install com.ibm.websphere.PORTAL.SERVER.v85\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -log /tmp/install-wp8500cf${CF_LEVEL}-log.xml\
 -nl en\
 -record /tmp/install-wp8500cf${CF_LEVEL}-response.xml\
 -repositories /net/files/srv/install/wpcfs/8500cf${CF_LEVEL}/server\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -properties \
user.wp.portal.userid,,com.ibm.websphere.PORTAL.SERVER.v85=$WPSADMUID,\
user.wp.portal.password,,com.ibm.websphere.PORTAL.SERVER.v85=$ENCRYPTED_WPSADMPWD,\
user.wp.was.userid,,com.ibm.websphere.PORTAL.SERVER.v85=$WASADMUID,\
user.wp.was.password,,com.ibm.websphere.PORTAL.SERVER.v85=$ENCRYPTED_WASADMPWD\
 -showVerboseProgress
```

**Server: wp85-1**

#### Change owership of DMGR profile

```
chown -R was:was /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/
```

#### Start DMGR

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init start
```

**Server: wp85-1**

#### Change ownership to was:was for files that JVM’s need

```
chown -R was:was /opt/IBM/WebSphere/PortalServer && \
chown -R was:was /opt/IBM/WebSphere/ConfigEngine && \
chown -R was:was /opt/IBM/WebSphere/wp_profile
```

**Server: wp85-1**

#### Apply CF14 to profile

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/PortalServer/bin/applyCF.sh -DPortalAdminPwd=$WPSADMPWD -DWasPassword=$WASADMPWD"
```

**Server: wp85-1**

#### Apply GRANTs to DB(s)

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties="/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties" grant-runtime-db-user-privileges"
```

**Server: wp85-1**

#### Switch traffic to primary WebSphere Portal Server node, and none to the additional nodes

```
cat > /tmp/switchTrafficToPrimaryPortal.py << EOF
cell = AdminControl.getCell()
serverClusters = AdminConfig.list('ServerCluster').splitlines()
for serverCluster in serverClusters:
  serverClusterName = AdminConfig.showAttribute(serverCluster,"name")
  clusterMembers = AdminConfig.list('ClusterMember', AdminConfig.getid( '/Cell:' + cell + '/ServerCluster:' + serverClusterName + '/')).splitlines()
  for clusterMember in clusterMembers:
    clusterMemberNodeName = AdminConfig.showAttribute(clusterMember,"nodeName")
    if clusterMemberNodeName == '${HOSTNAME}Node01':
      clusterMemberName = AdminConfig.showAttribute(clusterMember,"memberName")
      print 'enable traffic to ' + clusterMemberName + ' on ' + clusterMemberNodeName
      result = AdminTask.updateClusterMemberWeights('[-clusterName PortalCluster -members [[' + clusterMemberNodeName + ' ' + clusterMemberName + ' 2]]]')
    if clusterMemberNodeName != '${HOSTNAME}Node01':
      clusterMemberName = AdminConfig.showAttribute(clusterMember,"memberName")
      print 'disabling traffic to ' + clusterMemberName + ' on ' + clusterMemberNodeName
      result = AdminTask.updateClusterMemberWeights('[-clusterName PortalCluster -members [[' + clusterMemberNodeName + ' ' + clusterMemberName + ' 0]]]')

print "***** saving configuration *****"
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/switchTrafficToPrimaryPortal.py"
```

**Server: wp85-1**

#### Regenerate, and propagate plugin configuration

```
cat > /tmp/propagatePluginCfg.py << EOF
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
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

result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/propagatePluginCfg.py"
```

**Server: wp85-2**

#### Stopping ALL JVMs on additional node

```
/etc/init.d/${HOSTNAME}-C-Node01-WebSphere_Portal_was.init stop
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init stop
```

**Server: wp85-2**

#### Installing CF on additional node

```
ENCRYPTED_WASADMPWD=$(imcl encryptString $WASADMPWD)
ENCRYPTED_WPSADMPWD=$(imcl encryptString $WPSADMPWD)

imcl install com.ibm.websphere.PORTAL.SERVER.v85\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/PortalServer\
 -log /tmp/install-wp8500cf${CF_LEVEL}-log.xml\
 -nl en\
 -record /tmp/install-wp8500cf${CF_LEVEL}-response.xml\
 -repositories /net/files/srv/install/wpcfs/8500cf${CF_LEVEL}/server\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -properties \
user.wp.portal.userid,,com.ibm.websphere.PORTAL.SERVER.v85=$WPSADMUID,\
user.wp.portal.password,,com.ibm.websphere.PORTAL.SERVER.v85=$ENCRYPTED_WPSADMPWD,\
user.wp.was.userid,,com.ibm.websphere.PORTAL.SERVER.v85=$WASADMUID,\
user.wp.was.password,,com.ibm.websphere.PORTAL.SERVER.v85=$ENCRYPTED_WASADMPWD\
 -showVerboseProgress
```

**Server: wp85-2**

#### Change ownership to was:was for files that JVM’s need

```
chown -R was:was /opt/IBM/WebSphere/PortalServer && \
chown -R was:was /opt/IBM/WebSphere/ConfigEngine && \
chown -R was:was /opt/IBM/WebSphere/wp_profile
```

**Server: wp85-2**

#### Apply CF14 to profile

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/PortalServer/bin/applyCF.sh -DPortalAdminPwd=$WPSADMPWD -DWasPassword=$WASADMPWD"
```

**Server: wp85-1**

#### Complete CF WCM update

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh action-update-wcm-extensions -DWasPassword=$WASADMPWD -DPortalAdminPwd=$WPSADMPWD"
```

**Server: wp85-1**

#### Update DB2 DFT_QUERYOPT

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasPassword=$WASADMPWD -DPortalAdminPwd=$WPSADMPWD configure-jcr-db2-dft-queryopt"
```

**Server: wp85-1**

#### Update DB2 JCRDB for log archiving (\*optional\*)

**NB: ONLY PERFORM THIS TASK IF USING LOG ARCHIVING - I.E. HADR OR ROLLFORWARD RECOVERY!**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DWasPassword=$WASADMPWD -DPortalAdminPwd=$WPSADMPWD reconfigure-jcr-for-hadr"
```

**Server: wp85-1**

#### Send traffic to all nodes

```
cat > /tmp/enableTrafficToAllPortal.py << EOF
cell = AdminControl.getCell()
serverClusters = AdminConfig.list('ServerCluster').splitlines()
for serverCluster in serverClusters:
  serverClusterName = AdminConfig.showAttribute(serverCluster,"name")
  clusterMembers = AdminConfig.list('ClusterMember', AdminConfig.getid( '/Cell:' + cell + '/ServerCluster:' + serverClusterName + '/')).splitlines()
  for clusterMember in clusterMembers:
    clusterMemberNodeName = AdminConfig.showAttribute(clusterMember,"nodeName")
    clusterMemberName = AdminConfig.showAttribute(clusterMember,"memberName")
    print 'enable traffic to ' + clusterMemberName + ' on ' + clusterMemberNodeName
    result = AdminTask.updateClusterMemberWeights('[-clusterName PortalCluster -members [[' + clusterMemberNodeName + ' ' + clusterMemberName + ' 2]]]')

print "***** saving configuration *****"
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/enableTrafficToAllPortal.py"
```

**Server: wp85-1**

#### Enable nodeagent automatic file synchronization service

```
cat > /tmp/enableAutomaticFileSync.py << EOF
import re
servers = AdminConfig.list('Server').splitlines()
for server in servers:
  serverType = AdminConfig.showAttribute(server, 'serverType')
  if serverType == 'NODE_AGENT':
    services = AdminConfig.list('Service', server).splitlines()
    configSyncServiceRE = re.compile('.*ConfigSynchronizationService.*')
    for service in services:
      if configSyncServiceRE.match(service):
        serverName = AdminConfig.showAttribute(server,"name")
        print "enabling file synchronization service on " + serverName
        result = AdminConfig.modify(service, '[[autoSynchEnabled "true"]]')

print "synchronizing nodeagents"
result = AdminConfig.save()
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
result = AdminControl.invoke(dmgr, 'multiSync', '[false]')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/enableAutomaticFileSync.py"
```

**Server: wp85-1**

#### Enable automatic generation, propagation of plugin configuration

```
cat > /tmp/enablePluginAutomaticPropagation.py << EOF
print "enabling automatic generation, and propagation of plugin configuration"

pluginPropertiesIds = AdminConfig.list('PluginProperties').splitlines()
for pluginPropertiesId in pluginPropertiesIds:
  result = AdminConfig.modify(pluginPropertiesId, '[[PluginGeneration "AUTOMATIC"]]')
  result = AdminConfig.modify(pluginPropertiesId, '[[PluginPropagation "AUTOMATIC"]]')

print "***** saving configuration *****"
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython  -username $WASADMUID -password $WASADMPWD -f /tmp/enablePluginAutomaticPropagation.py"
```

**Server: wp85-1**

#### Perform full resynchronize of all node agents

```
cat > /tmp/fullSyncAllNodes.py << EOF
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  nodeCompleteObjectName = AdminControl.completeObjectName('type=NodeSync,node=' + node + ',*')
  if ( nodeCompleteObjectName != '' ):
    nodeAgentCompleteObjectName = AdminControl.completeObjectName('type=ConfigRepository,node=' + node + ',process=nodeagent,*')
    print "performing full resynchronize of " + node + ":"
    result = AdminControl.invoke(nodeCompleteObjectName, 'sync')
    result = AdminControl.invoke(nodeAgentCompleteObjectName, 'refreshRepositoryEpoch')
    result = AdminControl.invoke(cellCompleteobjectName, 'syncNode', '[' + node + ']')

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node

result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/fullSyncAllNodes.py"
```

**Server: wp85-1**

#### Regenerate, and propagate plugin configuration

```
cat > /tmp/propagatePluginCfg.py << EOF
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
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

result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username $WASADMUID -password $WASADMPWD -f /tmp/propagatePluginCfg.py"
```

**Server: wp85-1**

#### Re-Enable Step-Up Authentication, and Remember Me functionality \*only if used\*

Generate random password

```
export randstrng=`< /dev/urandom tr -dc _A-Z-a-z-0-9 | head -c${1:-32};echo;`
```

Enable Step-Up and Remember Me cookies

```
cat << EOF | su - was -s /bin/sh -c "tee -a /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties"
enable_rememberme=true
sua_user=suaUser
sua_serversecret_password=$randstrng
EOF

su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh -DSaveParentProperties=true -DparentProperties=/opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties enable-stepup-authentication"
```

**Server: wp85-1, wp85-2**

#### Run Portal Health Check after installation

```
su - was -s /bin/sh -c '/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh health-check-update'
```

**Server: wp85-1, wp85-2**

#### Correct errors found in Health Check log

```
grep ERROR $(ls -1 /opt/IBM/WebSphere/wp_profile/ConfigEngine/log/HealthCheck*log | tail -1)
```

**Server: wp85-1**

#### Enable syndication

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh enable-syndication-auto-scheduler"
```

**Server: wp85-1, wp85-2**

#### Cleaning up after CF installation

Remove saved passwords from wkplc\*.properties files

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/ConfigEngine/ConfigEngine.sh delete-passwords -DwasPassword=$WASADMPWD"
```

Delete wkplc parent file

```
rm -f /opt/IBM/WebSphere/wp_profile/ConfigEngine/properties/wkplc_parent.properties
```

### Change JDK to 1.8  \*optional\*

With CF14 its supported to use Java 1.8 rather than only 1.7.0 since GA (and 1.7.1 since CF05). So feel free to switch to 1.8, if your custom code on the Portal supports it. (I.E TALK WITH YOUR DEVELOPERS FIRST!)

**Server: wp85-1, wp85-2**

#### Stopping WebSphere Portal Server node servers

```
/etc/init.d/${HOSTNAME}-C-Node01-WebSphere_Portal_was.init stop
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init stop
```

**Server: wp85-1**

#### Stopping dmgr node server

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init stop
```

**Server: wp85-1, wp85-2**

#### Installing IBM WebSphere SDK Java 8.0.3.20 (From WAS 8.5.5.11)

```
imcl install com.ibm.websphere.IBMJAVA.v80\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -installFixes none\
 -log /tmp/install-ibmjava80320-log.xml\
 -nl en\
 -record /tmp/install-ibmjava80320-response.xml\
 -repositories /net/files/srv/install/ibmwasjava/80320\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -showVerboseProgress
```

**Server: wp85-1, wp85-2**

#### Updating unrestricted JCE policy files to support 4K key sizes

```
unzip -o -d /opt/IBM/WebSphere/AppServer/java_1.8_64/jre/lib/security/  /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

**Server: wp85-1, wp85-2**

#### Changing SDK for WAS in general

First check that SDK 1.8 is available - just to be sure

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -listAvailable
CWSDK1003I: Available SDKs :
CWSDK1005I: SDK name: 1.6_64
CWSDK1005I: SDK name: 1.7_64
CWSDK1005I: SDK name: 1.7.1_64
CWSDK1005I: SDK name: 1.8_64
CWSDK1001I: Successfully performed the requested managesdk task.
```

Determine "bitness"

```
if [ "$(uname -m)"=="x86_64" ]; then ARCH=64; else ARCH=32; fi
```

Set the default SDK for command line tools

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -setCommandDefault -sdkname 1.8_${ARCH}
CWSDK1021I: The command default SDK name is now set to 1.8_64.
CWSDK1001I: Successfully performed the requested managesdk task.
```

Change the default SDK for new profiles to 1.8

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -setNewProfileDefault -sdkname 1.8_${ARCH}
CWSDK1022I: New profile creation will now use SDK name 1.8_64.
CWSDK1001I: Successfully performed the requested managesdk task.
```

**Server: wp85-1, wp85-2**

#### Clean up AppServer base installation

```
/opt/IBM/WebSphere/AppServer/bin/osgiCfgInit.sh -washome
```

**Server: wp85-1**

#### Starting dmgr node server

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init start
```

**Server: wp85-1, wp85-2**

#### Starting WebSphere Portal Server node servers

```
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init start
```

**Server: wp85-1**

#### Changing SDK for DMGR profile

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -enableProfile -profileName Dmgr01 -sdkname 1.8_${ARCH} -enableServers -user wasadmin -password passw0rd
```

**Server: wp85-1, wp85-2**

#### Changing SDK for Portal profiles

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -enableProfile -profileName wp_profile -sdkname 1.8_${ARCH} -enableServers -user wasadmin -password passw0rd
```

Alternative you can use just set it for all profiles in one go.

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -enableProfileAll -sdkname 1.8_${ARCH} -enableServers -user wasadmin -password passw0rd
```

NB For all federated profiles you can only change SDK when the deployment manager is started.

**Server: wp85-1**

#### Make a full synchronization of cell

```
cat > /tmp/fullSyncAllNodes.py << EOF
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  nodeCompleteObjectName = AdminControl.completeObjectName('type=NodeSync,node=' + node + ',*')
  if ( nodeCompleteObjectName != '' ):
    nodeAgentCompleteObjectName = AdminControl.completeObjectName('type=ConfigRepository,node=' + node + ',process=nodeagent,*')
    print "performing full resynchronize of " + node + ":"
    result = AdminControl.invoke(nodeCompleteObjectName, 'sync')
    result = AdminControl.invoke(nodeAgentCompleteObjectName, 'refreshRepositoryEpoch')
    result = AdminControl.invoke(cellCompleteobjectName, 'syncNode', '[' + node + ']')

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node

result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/fullSyncAllNodes.py"
```

**Server: wp85-1, wp85-2**

#### Synchronize nodes manually \*optional task\*

It can happen at this point that one of the nodes stops to trust the DMGR, and the synchronization fails. So then just stop the node agent, and servers for that node, and run syncnode.sh

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers"
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/syncNode.sh wp85-1 -username wasadmin -password passw0rd"
su - was -s /bin/sh -c "/opt/IBM/WebSphere/wp_profile/bin/startNode.sh"
```

**Server: wp85-1, wp85-2**

#### Stopping WebSphere Portal Server node servers

```
/etc/init.d/${HOSTNAME}-C-Node01-WebSphere_Portal_was.init stop
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init stop
```

**Server: wp85-1**

#### Stopping dmgr node server

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init stop
```

**Server: wp85-1**

#### Clean up Dmgr01 profile after fix installation

```
rm -fr /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/temp/* \
 /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/wstemp/* \
 /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/temp/*
su - was -s /bin/sh -c /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/osgiCfgInit.sh
```

**Server: wp85-1, wp85-2**

#### Clean up wp_profiles

```
rm -fr /opt/IBM/WebSphere/wp_profile/temp/* \
 /opt/IBM/WebSphere/wp_profile/wstemp/* \
 /opt/IBM/WebSphere/wp_profile/config/temp/*
su - was -s /bin/sh -c /opt/IBM/WebSphere/wp_profile/bin/osgiCfgInit.sh
```

**Server: wp85-1**

#### Ensure that DMGR profile are owned my was:was

```
chown -R was:was /opt/IBM/WebSphere/AppServer/profiles/Dmgr01
```

**Server: wp85-1 wp85-2**

#### Ensure that application server profiles are owned my was:was

```
chown -R was:was /opt/IBM/WebSphere/PortalServer && \
chown -R was:was /opt/IBM/WebSphere/ConfigEngine && \
chown -R was:was /opt/IBM/WebSphere/wp_profile
```

**Server: wp85-1**

#### Starting dmgr node server

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init start
```

**Server: wp85-1, wp85-2**

#### Starting WebSphere Portal Server node servers

```
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init start
/etc/init.d/${HOSTNAME}-C-Node01-WebSphere_Portal_was.init start
```

# Links

- [WAS 8.5.5 Product Documentation](https://www-01.ibm.com/support/knowledgecenter/SSEQTP_8.5.5/as_ditamaps/was855_welcome_base_dist_iseries.html?lang=en)
- [WP/WCM 8.5 Product Documentation](https://www-01.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/welcome/wp_welcome.html?lang=en)
- [Fixpacks and fixes for Portal](http://www-01.ibm.com/support/docview.wss?uid=swg27007603)
- [WP/WCM 8.5.0.0 CF Standalone installation instructions](http://www-10.lotus.com/ldd/portalwiki.nsf/xpDocViewer.xsp?lookupName=Combined+Cumulative+Fix+Readme+V8.5.0.0#action=openDocument&res_title=IBM_WebSphere_Portal_V8.5.0.0_combined_cumulative_fix_instructions_cluster_cf8500&content=pdcontent)

  /
