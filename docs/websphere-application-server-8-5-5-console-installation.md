# IBM Websphere Application Server 8.5.5 console installation

*Installing IBM WebSphere Application Server 8.5.5.11 using only commands*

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

| **Purpose**       | **User name**       | **Password** | **Context**      |
|-------------------|---------------------|--------------|------------------|
| WAS Server ID     | wasadmin            | passw0rd     | LDAP/VMM         |
| Kerberos SPN user | krb_app@EXAMPLE.LAN | passw0rd     | Active Directory |
| Super user        | dilbert             | passw0rd     | LDAP/VMM         |
| WAS runtime user  | was                 | *\[none\]*   | *OS*             |
| IHS runtime user  | ihs                 | *\[none\]*   | *OS*             |

#### General Group Informations

| **Purpose**        | **Group name** | **Members** | **Context** |
|--------------------|----------------|-------------|-------------|
| WAS Administrators | wasadmins      | dilbert     | LDAP/VMM    |
| WAS Monitors       | wasmonitors    | wally       | LDAP/VMM    |
| WAS runtime group  | was            | was         | OS          |
| IHS runtime group  | ihs            | ihs         | OS          |

## Network Environment:

### Nodes:

| **Purpose** | **FQDN** | **Aliases** |
|----|----|----|
| Primary Portal Server and deployment manager | was855-1.example.com |  |
| Additional Portal Server | was855-2.example.com |  |
| Web Frontend | ihs855-1.dmz.example.com |  |
| Web Frontend | ihs855-2.dmz.example.hcom |  |
| Load Balancer | edge855-1.dmz.example.com |  |
| Load Balancer | edge855-2.dmz.example.com |  |
| Edge Cluster IP | was855.dmz.example.com | apps.example.com |

### Domain Name System:

| DNS server 1:       | 172.16.226.20                           |
|---------------------|-----------------------------------------|
| DNS server 2:       |                                         |
| Domain name:        | example.com                             |
| Domain search list: | example.com,example.lan,dmz.example.com |

### Networks:

| **Purpose** | **Public Interface** | **Heartbeat Interface** | **Backup Interface** |
|----|----|----|----|
| Network Address: | 172.16.226.0 |  |  |
| Netmask: | 255.255.255.0 |  |  |
| Gateway: | 172.16.226.254 |  |  |
| was85 | 172.16.226.110 |  |  |
| was855-1 | 172.16.226.111 |  |  |
| was855-2 | 172.16.226.112 |  |  |
| ihs855-1 | 172.16.226.88 |  |  |
| ihs855-2 | 172.16.226.89 |  |  |
| edge85-1 | 172.16.226.55 |  |  |
| edge85-2 | 172.16.226.56 |  |  |

## Database Servers:

### DB2:

| **Host name:** | db2.example.com |
|----|----|
| **Port:** | 50001 |
| **Server Instance:** | db2inst1 |
| **Client Instance:** | N/A |
| **Client Instance user:** | N/A |
| **Client Instance user home directory:** | N/A |
| **JDBC String:** | jdbc:db2://db2.example.com:50001/was85DB:returnAlias=0; |
| **JDBC driver class path:** | /opt/ibm/db2/V10.1/java/db2jcc4.jar:/opt/ibm/db2/V10.1/java/db2jcc_license_cu.jar |
| **JDBC java class:** | com.ibm.db2.jcc.DB2Driver |
| **JDBC provider name:** | wpdbJDBC_db2 |

#### Databases:

| **Datasource:** | **Database:** | **Schema:** | **User:** | **Password:** |
|-----------------|---------------|-------------|-----------|---------------|
| wpdbDS          | was855DB      | SAMPLE      | db2inst1  | passw0rd      |

### LDAP

| **LDAP host name:**                 | ldap.example.com             |
|-------------------------------------|------------------------------|
| **LDAP port:**                      | 636                          |
| **LDAP Type**                       | IDS                          |
| **BaseDN:**                         | o=example                    |
| **Bind DN:**                        | cn=ldapbind,ou=DSA,o=example |
| **Bind DN Password:**               | passw0rd                     |
| **User Filter:**                    | (objectclass=inetOrgPerson)  |
| **Group Filter:**                   | (objectclass=groupOfNames)   |
| **WAS login attribute:**            | uid                          |
| **WAS group member attribute:**     | member                       |
| **WAS group member scope:**         | nested                       |
| **WAS group membership attribute:** | ibm-allGroups                |
| **WAS group membership scope:**     | nested                       |

## WebSphere Application Server

### WAS Administrative Console

| **URL:**                    | http://was855-1.example.com:9060/admin |
|-----------------------------|----------------------------------------|
| **User account repository** | Federated repository                   |
| **Cell name:**              | was855Cell01                           |

### Clusters

| **Name**      | **Members**                                   |
|---------------|-----------------------------------------------|
| serverCluster | was855-1Node01/server1,was855-2Node01/server1 |

### Nodes and servers

| **Server**           | **Node**            | **WAS Server** |
|----------------------|---------------------|----------------|
| was855-1.example.com | was855CellManager01 | dmgr           |
| was855-1.example.com | was855-1Node01      | nodeagent      |
| was855-1.example.com | was855-1Node01      | server1        |
| was855-2.example.com | was855-2Node01      | nodeagent      |
| was855-2.example.com | was855-2Node01      | server1        |

### Server configurations

#### was855CellManager01/dmgr

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### was855-1Node01/nodeagent

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### was855-1Node01/server1

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### was855-2Node01/nodeagent

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

#### was855-2Node01/server1

| **Setting**            | **Value** |
|------------------------|-----------|
| Heap size (min/max):   |           |
| Classpath:             |           |
| Generic JVM arguments: |           |
| Run As User:           | was       |
| Run As Group:          | was       |
| Umask                  | 0022      |

### Server listening ports

#### was855CellManager01/dmgr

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
| OVERLAY_UDP_LISTENER_ADDRESS          | 11005    |
| OVERLAY_TCP_LISTENER_ADDRESS          | 11006    |
| DataPowerMgr_inbound_secure           | 5555     |
| STATUS_LISTENER_ADDRESS               | 9420     |

#### was855-1Node01/nodeagent

| **Port Name**                         | **Port** |
|---------------------------------------|----------|
| BOOTSTRAP_ADDRESS                     | 2809     |
| ORB_LISTENER_ADDRESS                  | 9900     |
| CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS | 9202     |
| CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS | 9201     |
| DCS_UNICAST_ADDRESS                   | 9354     |
| NODE_DISCOVERY_ADDRESS                | 7272     |
| NODE_IPV6_MULTICAST_DISCOVERY_ADDRESS | 5001     |
| NODE_MULTICAST_DISCOVERY_ADDRESS      | 5000     |
| SAS_SSL_SERVERAUTH_LISTENER_ADDRESS   | 9901     |
| SOAP_CONNECTOR_ADDRESS                | 8878     |
| IPC_CONNECTOR_ADDRESS                 | 9629     |
| XDAGENT_PORT                          | 7062     |
| OVERLAY_TCP_LISTENER_ADDRESS          | 11007    |
| OVERLAY_UDP_LISTENER_ADDRESS          | 11008    |

#### was855-1Node01/server1

| **Port Name**                         | **Port** |
|---------------------------------------|----------|
| BOOTSTRAP_ADDRESS                     | 9810     |
| SOAP_CONNECTOR_ADDRESS                | 8880     |
| ORB_LISTENER_ADDRESS                  | 9101     |
| SAS_SSL_SERVERAUTH_LISTENER_ADDRESS   | 9406     |
| CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS | 9405     |
| CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS | 9404     |
| WC_adminhost                          | 9061     |
| WC_defaulthost                        | 9080     |
| DCS_UNICAST_ADDRESS                   | 9353     |
| WC_adminhost_secure                   | 9044     |
| WC_defaulthost_secure                 | 9443     |
| SIP_DEFAULTHOST                       | 5060     |
| SIP_DEFAULTHOST_SECURE                | 5061     |
| SIB_ENDPOINT_ADDRESS                  | 7276     |
| SIB_ENDPOINT_SECURE_ADDRESS           | 7286     |
| SIB_MQ_ENDPOINT_ADDRESS               | 5558     |
| SIB_MQ_ENDPOINT_SECURE_ADDRESS        | 5578     |
| IPC_CONNECTOR_ADDRESS                 | 9633     |
| OVERLAY_UDP_LISTENER_ADDRESS          | 11003    |
| OVERLAY_TCP_LISTENER_ADDRESS          | 11004    |

#### was855-2Node01/nodeagent

| **Port Name**                         | **Port** |
|---------------------------------------|----------|
| BOOTSTRAP_ADDRESS                     | 2809     |
| ORB_LISTENER_ADDRESS                  | 9900     |
| CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS | 9202     |
| CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS | 9201     |
| DCS_UNICAST_ADDRESS                   | 9354     |
| NODE_DISCOVERY_ADDRESS                | 7272     |
| NODE_IPV6_MULTICAST_DISCOVERY_ADDRESS | 5001     |
| NODE_MULTICAST_DISCOVERY_ADDRESS      | 5000     |
| SAS_SSL_SERVERAUTH_LISTENER_ADDRESS   | 9901     |
| SOAP_CONNECTOR_ADDRESS                | 8878     |
| IPC_CONNECTOR_ADDRESS                 | 9629     |
| XDAGENT_PORT                          | 7062     |
| OVERLAY_TCP_LISTENER_ADDRESS          | 11005    |
| OVERLAY_UDP_LISTENER_ADDRESS          | 11006    |

#### was855-2Node01/server1

| **Port Name**                         | **Port** |
|---------------------------------------|----------|
| BOOTSTRAP_ADDRESS                     | 9810     |
| SOAP_CONNECTOR_ADDRESS                | 8880     |
| ORB_LISTENER_ADDRESS                  | 9100     |
| SAS_SSL_SERVERAUTH_LISTENER_ADDRESS   | 9401     |
| CSIV2_SSL_SERVERAUTH_LISTENER_ADDRESS | 9403     |
| CSIV2_SSL_MUTUALAUTH_LISTENER_ADDRESS | 9402     |
| WC_adminhost                          | 9060     |
| WC_defaulthost                        | 9080     |
| DCS_UNICAST_ADDRESS                   | 9353     |
| WC_adminhost_secure                   | 9043     |
| WC_defaulthost_secure                 | 9443     |
| SIP_DEFAULTHOST                       | 5060     |
| SIP_DEFAULTHOST_SECURE                | 5061     |
| SIB_ENDPOINT_ADDRESS                  | 7276     |
| SIB_ENDPOINT_SECURE_ADDRESS           | 7286     |
| SIB_MQ_ENDPOINT_ADDRESS               | 5558     |
| SIB_MQ_ENDPOINT_SECURE_ADDRESS        | 5578     |
| IPC_CONNECTOR_ADDRESS                 | 9633     |
| OVERLAY_UDP_LISTENER_ADDRESS          | 11003    |
| OVERLAY_TCP_LISTENER_ADDRESS          | 11004    |

### Security

#### LTPA (NB: LTPA cookie names are case sensitive):

| **Key location:** | /net/main/srv/common-setup/ltpa/example-ltpa.key |
|----|----|
| **Key password:** | passw0rd |
| **Realm:** | ldap.example.com:636 |
| **Domain:** | .example.com |
| **Interoperability mode:** | On |
| **LTPA V1 cookie name:** | LtpaToken |
| **LTPA V2 cookie name:** | LtpaToken2 |

#### SPNEGO

| **User account DN:** | cn=krb_was85,ou=Service Accounts,dc=example,dc=lan |
|----|----|
| **User account password:** | passw0rd |
| **Dynamically update SPNEGO:** | true |
| **Enable SPNEGO:** | true |
| **Allow fall back to application authentication mechanism:** | true |
| **Keytab file:** | /opt/IBM/WebSphere/spnego/krb_was85.keytab |
| **Kerberos configuration file:** | /opt/IBM/WebSphere/spnego/krb5.conf |
| **Service principle name:** | HTTP/was85.example.com@EXAMPLE.LAN |
| **Kerberos realm name:** | EXAMPLE.LAN |
| **Filter criteria:** | request-url!=noSPNEGO |
| **Filter class:** |  |
| **SPNEGO not supported error page URL:** | http://was85.example.com/TAIRedirect.html |
| **NTLM token received error page URL:** | http://was85.example.com/TAIRedirect.html |
| **Trim Kerberos realm from principal name:** | true |
| **Enable delegation of Kerberos credentials:** | true |

#### Federated repositories

| **Primary administrative user name (Server ID):** | uid=wasadmin,ou=users,o=example |
|----|----|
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
| LOG_ROOT | /net/files/srv/logs/was/\${WAS_CELL_NAME} | Node=was855CellManager01 |
| LOG_ROOT | /net/files/srv/logs/was/\${WAS_CELL_NAME} | Node=was855-2Node01 |
| LOG_ROOT | /net/files/srv/logs/was/\${WAS_CELL_NAME} | Node=was855-1Node01 |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=was855CellManager01,Server=dmgr |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=ihs855-2UnmanagedNode,Server=webserver1 |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=was855-2Node01,Server=server1_was855-2 |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=was855-1Node01,Server=server1 |
| SERVER_LOG_ROOT | \${LOG_ROOT}/\${WAS_SERVER_NAME} | Node=ihs855-1UnmanagedNode,Server=webserver1 |

### IBM Portal / IBM Web Content Management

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

### ihs855-1.dmz.example.com

| **Database:** | /opt/IBM/HTTPServer/conf/ihs855-1.dmz.example.com.kdb |
|---------------|-------------------------------------------------------|
| **Password:** | passw0rd                                              |

### ihs855-2.dmz.example.com

| **Database:** | /opt/IBM/HTTPServer/conf/ihs855-2.dmz.example.com.kdb |
|---------------|-------------------------------------------------------|
| **Password:** | passw0rd                                              |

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

## Common configuration, and installations for all nodes

### OS preparation

**Server: was855-1 was855-2**

Remove 172.0.0.2 reference from local hosts file

```
sed -i 's/^127\.0\.0\.2/#127.0.0.2/g' /etc/hosts
```

**Server: was855-1 was855-2**

Mount NFS share with installation files to server.

```
mkdir -p /net/
mount 
```

**Server: was855-1 was855-2**

Increase “number of files open” limit:

```
cat >> /etc/security/limits.conf << EOT
root             soft   nofile           20000
root             hard   nofile           20000
EOT

logout
```

And log in again

**Server: was855-1 was855-2 ihs855-1 ihs855-2 edge85-1 edge85-2**

Use BASH!

```
bash
```

**Server: was855-1 was855-2**

If using WPARs, then ensure that WAS can install on AIX with WPAR:

```
export JAVA_COMPILER=NONE
```

**Server: was855-1 was855-2 ihs855-1 ihs855-2 edge85-1 edge85-2**

Setup an alias for l

```
alias l='ls -aFl'
```

### Installing IBM Installation Manager

**Server: was855-1 was855-2 ihs855-1 ihs855-2 edge85-1 edge85-2**

#### Installing IM 1.8.2.0

```
/net/files/srv/install/im/1800/linux64/tools/imcl install com.ibm.cic.agent\
 -acceptLicense\
 -eclipseLocation /opt/IBM/InstallationManager\
 -installationDirectory /opt/IBM/InstallationManager\
 -installFixes none\
 -log /tmp/update-im1820-log.xml\
 -nl en\
 -record /tmp/update-im1820-response.xml\
 -repositories /net/files/srv/install/im/1800/linux64\,\
/net/files/srv/install/imfps/1820\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -showVerboseProgress
```

**Server: was855-1 was855-2 ihs855-1 ihs855-2 edge85-1 edge85-2**

#### Add imcl to PATH

```
cat > /etc/profile.d/imcl_path.sh << EOF
#!/bin/sh
test \$UID -lt 100 && PATH=\${PATH}:/opt/IBM/InstallationManager/eclipse/tools
export PATH
EOF
. /etc/profile.d/imcl_path.sh
```

**Server: was855-1 was855-2 ihs855-1 ihs855-2 edge85-1 edge85-2**

#### Add imcl bash completion

```
wget -O /etc/bash_completion.d/imcl "https://raw.githubusercontent.com/atterdag/bash-completion-imcl/master/imcl"
. /etc/bash_completion.d/imcl
```

### Installing IBM WebSphere Application Server

This is just an example on how to install a WAS GA plus FP. At a later chapter we'll go through how to update the installation to FP8.

#### Installing IBM WebSphere Application Server 8.5.5.2

**Server: was855-1 was855-2**

```
imcl install com.ibm.websphere.ND.v85\
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/AppServer\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -installFixes none\
 -log /tmp/install-was8552-log.xml\
 -nl en\
 -record /tmp/install-was8552-response.xml\
 -repositories /net/files/srv/install/was/8550,\
/net/files/srv/install/wasfps/8552/was\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -showVerboseProgress
```

#### Installing IBM WebSphere SDK Java 7.0.6.1

**Server: was855-1 was855-2**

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

#### Installing IBM WebSphere SDK Java 7.1.0.0

Only in WAS 8.5.5.2 was IBM Java 7.1 available

**Server: was855-1 was855-2**

```
imcl install com.ibm.websphere.IBMJAVA.v71\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -installFixes none\
 -log /tmp/install-ibmjava7100-log.xml\
 -nl en\
 -record /tmp/install-ibmjava7100-response.xml\
 -repositories /net/files/srv/install/ibmwasjava/7100\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

### Installing DB2 Runtime Client 10.5.0.5

**was855-1 was855-2**

```
/net/files/srv/install/db2wse/10503/linux64/server_r/db2_install -b /opt/ibm/db2/V10.5 -p RTCL && \
/net/files/srv/install/db2fps/10505/linux64/universal/installFixPack -b /opt/ibm/db2/V10.5 -n
```

## Standard configuration of WAS components

### Changing SDK for WAS in general

**Server: was855-1 was855-2**

#### First check that SDK 1.7 is available - just to be sure

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -listAvailable
CWSDK1003I: Available SDKs :
CWSDK1005I: SDK name: 1.6_64
CWSDK1005I: SDK name: 1.7_64
CWSDK1005I: SDK name: 1.7.1_64
CWSDK1001I: Successfully performed the requested managesdk task.
```

**Server: was855-1 was855-2**

#### Determine "bitness"

```
if [ "$(uname -m)" = "x86_64" ]; then ARCH=64; else ARCH=32; fi
```

**Server: was855-1 was855-2**

#### Set the default SDK for command line tools

Java 7.1.0.0 seems to core dump on SLES 11 SP3, so we just stick with 7.0.6.1 for now

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -setCommandDefault -sdkname 1.7.1_${ARCH}
CWSDK1021I: The command default SDK name is now set to 1.7.1_64.
CWSDK1001I: Successfully performed the requested managesdk task.
```

**Server: was855-1 was855-2**

#### Change the default SDK for new profiles to 1.7

```
/opt/IBM/WebSphere/AppServer/bin/managesdk.sh -setNewProfileDefault -sdkname 1.7.1_${ARCH}
CWSDK1022I: New profile creation will now use SDK name 1.7.1_64.
CWSDK1001I: Successfully performed the requested managesdk task.
```

## Creating WAS cell

### Create, and configure deployment manager

**Server: was855-1**

#### Creating  a Deployment Manager

We'll create the DMGR profile without any security, but we'll configure it later.

##### Using default ports

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management -hostName ${HOSTNAME}.example.com -profileName Dmgr01 -profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -cellName ${HOSTNAME}Cell01 -nodeName ${HOSTNAME}CellManager01 -enableAdminSecurity false -defaultPorts
```

##### Using a starting port

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management -hostName ${HOSTNAME}.example.com -profileName Dmgr01 -profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -cellName ${HOSTNAME}Cell01 -nodeName ${HOSTNAME}CellManager01 -enableAdminSecurity false  -startingPort 20000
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
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/management -hostName ${HOSTNAME}.example.com -profileName Dmgr01 -profilePath /opt/IBM/WebSphere/AppServer/profiles/Dmgr01 -cellName ${HOSTNAME}Cell01 -nodeName ${HOSTNAME}CellManager01 -enableAdminSecurity false -portsFile /tmp/dmgr_ports.props
```

**Server: was855-1**

#### Start DMGR

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
```

**Server: some WAS**

#### Exporting LTPA key from existing WAS environment

```
cat > /tmp/manageLTPAKeys.py << EOF
def printUsage():
    print ''
    print 'Usage: \$WAS_HOME/bin/wsadmin -lang jython'
    print '[-profileName profilename]'
    print '[-user username] [-password password]'
    print '-f /tmp/manageLTPAKeys.py'
    print '<export|import> LTPAKeyFile key_password'
    print '      $WAS_HOME     is the installation directory for WebSphere'
    print '                     Application Server'
    print '      profilename   is the WebSphere Application Server profile'
    print '      username      is the WebSphere Application Server'
    print '                     user'
    print '      password      is the user password'
    print '      export|import either export, or import key'
    print '      LTPAKeyFile   is the file from which you are'
    print '                     importing the LTPA keys'
    print '      key_password  is the password that was used to'
    print '                     encrypt the keys'
    print ''
    print 'Sample:'
    print '===================================================================='
    print '/opt/IBM/WebSphere/AppServer/bin/wsadmin.sh -lang jython'
    print ' -profileName Dmgr01 -user wasadmin -password passw0rd' 
    print ' -f \"/tmp/manageLTPAKeys.py\" \"/tmp/example-ltpa.key\"  \"passw0rd\"'
    print '===================================================================='
    print ''

if not (len(sys.argv) == 3):
   sys.stderr.write('Invalid number of arguments\n')
   printUsage()
   sys.exit(101)

operation=sys.argv[0]
filename=sys.argv[1]
password=sys.argv[2]

if ( operation == 'export' ):
  result = AdminTask.exportLTPAKeys('-ltpaKeyFile ' + filename + ' -password ' + password)
elif ( operation == 'import' ):
  result = AdminTask.importLTPAKeys('-ltpaKeyFile ' + filename + ' -password ' + password)
else:
  print 'does not understand operation ' + operation

print '===================================================='
print 'LTPA key have successfully been ' + operation + 'ed!'
print '===================================================='
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/manageLTPAKeys.py export /net/main/srv/common-setup/ltpa/example-ltpa.key passw0rd
```

**Server: was855-1**

#### Importing LTPA key

```
cat > /tmp/manageLTPAKeys.py << EOF
def printUsage():
    print ''
    print 'Usage: \$WAS_HOME/bin/wsadmin -lang jython'
    print '[-profileName profilename]'
    print '[-user username] [-password password]'
    print '-f /tmp/manageLTPAKeys.py'
    print '<export|import> LTPAKeyFile key_password'
    print '      $WAS_HOME     is the installation directory for WebSphere'
    print '                     Application Server'
    print '      profilename   is the WebSphere Application Server profile'
    print '      username      is the WebSphere Application Server'
    print '                     user'
    print '      password      is the user password'
    print '      export|import either export, or import key'
    print '      LTPAKeyFile   is the file from which you are'
    print '                     importing the LTPA keys'
    print '      key_password  is the password that was used to'
    print '                     encrypt the keys'
    print ''
    print 'Sample:'
    print '===================================================================='
    print '/opt/IBM/WebSphere/AppServer/bin/wsadmin.sh -lang jython'
    print ' -profileName Dmgr01 -user wasadmin -password passw0rd' 
    print ' -f \"/tmp/manageLTPAKeys.py\" \"/tmp/example-ltpa.key\"  \"passw0rd\"'
    print '===================================================================='
    print ''

if not (len(sys.argv) == 3):
   sys.stderr.write('Invalid number of arguments\n')
   printUsage()
   sys.exit(101)

operation=sys.argv[0]
filename=sys.argv[1]
password=sys.argv[2]

if ( operation == 'export' ):
  result = AdminTask.exportLTPAKeys('-ltpaKeyFile ' + filename + ' -password ' + password)
elif ( operation == 'import' ):
  result = AdminTask.importLTPAKeys('-ltpaKeyFile ' + filename + ' -password ' + password)
else:
  print 'does not understand operation ' + operation

print '===================================================='
print 'LTPA key have successfully been ' + operation + 'ed!'
print '===================================================='
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -f /tmp/manageLTPAKeys.py import /net/main/srv/common-setup/ltpa/example-ltpa.key passw0rd
```

**Server: was855-1**

#### Configure LTPA single sign-on

```
cat > /tmp/configureLTPA.py << EOF
def printUsage():
    print ''
    print 'Usage: \$WAS_HOME/bin/wsadmin -lang jython'
    print '[-profileName profilename]'
    print '[-user username] [-password password]'
    print '-f /tmp/configureLTPA.py'
    print '<domain name>'
    print '      $WAS_HOME     is the installation directory for WebSphere'
    print '                     Application Server'
    print '      profilename   is the WebSphere Application Server profile'
    print '      username      is the WebSphere Application Server'
    print '                     user'
    print '      password      is the user password'
    print '      <domain name> is the DNS domain name of services that can'
    print '                     consume the LTPA cookie'
    print ''
    print 'Sample:'
    print '===================================================================='
    print '/opt/IBM/WebSphere/AppServer/bin/wsadmin.sh -lang jython'
    print ' -profileName Dmgr01 -user wasadmin -password passw0rd' 
    print ' -f \"/tmp/configureLTPA.py\" \".example.com\"'
    print '===================================================================='
    print ''

if not (len(sys.argv) == 1):
   sys.stderr.write('Invalid number of arguments\n')
   printUsage()
   sys.exit(101)

ssoDomain = sys.argv[0]

print 'set single sign-on domain, and enable LTPA interoperability mode'
result = AdminTask.configureSingleSignon('-enable true -domainName "' + ssoDomain + '" -interoperable true -requiresSSL false')

print 'setting LTPA v1 token names to LtpaToken'
result = AdminTask.setAdminActiveSecuritySettings('[-customProperties[\"com.ibm.websphere.security.customLTPACookieName=LtpaToken\"]]')
print 'setting LTPA v2 token names to LtpaToken2'
result = AdminTask.setAdminActiveSecuritySettings('[-customProperties[\"com.ibm.websphere.security.customSSOCookieName=LtpaToken2\"]]')

print '***** saving configuration *****'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -f /tmp/configureLTPA.py ".example.com"
```

**Server: was855-1**

#### Importing custom SSL CA(s)

*NB: The following commands expect the SSL certificates to be PEM (ASCII) formatted, and with the .cer extension. And don't use spaces in the filenames.*

Check the certificates directory

```
ls -1 /net/main/srv/common-setup/ssl/ca-certs/
example-ca.cer
```

Create script to import certificates

```
cat > /tmp/importCACert.py << EOF
import re 

def printUsage():
    print ""
    print "Usage: install_root/bin/wsadmin -lang jython"
    print "[-user username] [-password password]"
    print "-f /tmp/importCACert.py CaFile label"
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

print 'Adding custom ' + ca_alias + ' CA to cell default trust store' 
result = AdminTask.addSignerCertificate('[-keyStoreName CellDefaultTrustStore -keyStoreScope (cell):' + cell + ' -certificateFilePath ' + ca_path + ' -base64Encoded true -certificateAlias ' + ca_alias + ' ]') 
print '*** saving configuration ***' 
result = AdminConfig.save() 
EOF
```

Import certificates in directory

```
for CERTFILE in `ls -1 /net/main/srv/common-setup/ssl/ca-certs/*`; do
  CERTLABEL=`basename $CERTFILE | sed 's|\.cer$||'`
  /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -f /tmp/importCACert.py ${CERTFILE} ${CERTLABEL}
done
```

**Server: was855-1**

#### Restart deployment manager

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
```

**Server: was855-1**

#### Configure VMM

```
cat > /tmp/configureVMM.py << EOF
##############################################################################
# Set values according to your LDAP environment                              #
##############################################################################
ldapBaseDN = 'o=example'
ldapBindDN = 'cn=ldapbind,ou=DSA,o=example'
ldapBindPW = 'passw0rd'
ldapGroupOC = 'groupOfNames'
ldapHostName = 'sdsm.example.com'
ldapMemberAttribute = 'member'
ldapMemberScope = 'nested'
ldapMembershipAttribute = 'ibm-allGroups'
ldapMembershipScope = 'nested'
ldapPort = '636'
ldapSSL = 'true'
ldapTimeout = '30'
ldapType = 'IDS'
ldapUserIdAttribute = 'uid'
ldapUserOC = 'inetOrgPerson'
backupLdapHostName = 'sdss.example.com'
backupLdapPort = '636'
primaryAdminId = 'wasadmin'
serverId = 'wasadmin'
serverIdPassword = 'passw0rd'
vmmBaseDN = ldapBaseDN
vmmRealmID = ldapHostName + ':' + ldapPort
vmmRepositoryID = 'RepositoryID_' + ldapHostName + ':' + ldapPort

##############################################################################
# No need to change anything after this point ...                            #
##############################################################################
cell = AdminControl.getCell()
print 'read cell name: ' + cell
 
print 'create federated repository ' + vmmRepositoryID
if ( ldapSSL == 'true' ):
  result = AdminTask.createIdMgrLDAPRepository('[-default true -id ' + vmmRepositoryID + ' -adapterClassName com.ibm.ws.wim.adapter.ldap.LdapAdapter -ldapServerType ' + ldapType + ' -sslConfiguration -certificateMapMode exactdn -supportChangeLog none -certificateFilter -loginProperties ' + ldapUserIdAttribute + ']')
else:
  result = AdminTask.createIdMgrLDAPRepository('[-default true -id ' + vmmRepositoryID + ' -adapterClassName com.ibm.ws.wim.adapter.ldap.LdapAdapter -ldapServerType ' + ldapType + ' -supportChangeLog none -loginProperties ' + ldapUserIdAttribute + ']')
 
print 'adding LDAP server to repository ' + vmmRepositoryID
if ( ldapSSL == 'true' ):
  result = AdminTask.addIdMgrLDAPServer('[-id ' + vmmRepositoryID + ' -host ' + ldapHostName + ' -bindDN "' + ldapBindDN + '" -bindPassword "' + ldapBindPW + '" -referal ignore -sslEnabled ' + ldapSSL + ' -ldapServerType ' + ldapType + ' -sslConfiguration -certificateMapMode exactdn -certificateFilter -authentication simple -port  ' + ldapPort + ']') 
else:
  result = AdminTask.addIdMgrLDAPServer('[-id ' + vmmRepositoryID + ' -host ' + ldapHostName + ' -bindDN "' + ldapBindDN + '" -bindPassword "' + ldapBindPW + '" -referal ignore -sslEnabled ' + ldapSSL + ' -ldapServerType ' + ldapType + ' -authentication simple -port  ' + ldapPort + ']') 

if ( backupLdapHostName != '' ):
  print 'adding backup LDAP server to repository'
  result = AdminTask.addIdMgrLDAPBackupServer('[-id ' + vmmRepositoryID + ' -primary_host ' + ldapHostName + ' -host ' + backupLdapHostName + ' -port ' + backupLdapPort + ']')

print 'setting LDAP connection timeout on ' + vmmRepositoryID
result = AdminTask.updateIdMgrLDAPServer('[-id ' + vmmRepositoryID + ' -host ' + ldapHostName + ' -connectTimeout ' + ldapTimeout + ']')
 
print 'defining LDAP search limits on ' + vmmRepositoryID
result = AdminTask.updateIdMgrLDAPRepository('[-id ' + vmmRepositoryID + ' -searchTimeLimit 120000 -searchCountLimit 500]')
 
print 'disabling obsolute LDAP connection pool ' + vmmRepositoryID
result = AdminTask.updateIdMgrLDAPServer('[-id ' + vmmRepositoryID + ' -host ' + ldapHostName + ' -connectionPool false]')
 
print 'configuring LDAP connection pool size ' + vmmRepositoryID
result = AdminTask.setIdMgrLDAPContextPool('[-id ' + vmmRepositoryID + ' -enabled true -initPoolSize 1 -maxPoolSize 20 -prefPoolSize 3 -poolTimeOut 2700]')
 
print 'defining LDAP attribute cache size on ' + vmmRepositoryID
result = AdminTask.setIdMgrLDAPAttrCache('[-id ' + vmmRepositoryID + ' -enabled true -cacheSize 4000 -cacheDistPolicy none -cacheTimeOut 1200]')
 
print 'defining LDAP results cache size on ' + vmmRepositoryID
result = AdminTask.setIdMgrLDAPSearchResultCache('[-id ' + vmmRepositoryID + ' -enabled true -cacheSize 2000 -cacheDistPolicy none -cacheTimeOut 600]')
 
print 'defining LDAP group search filter for ' + vmmRepositoryID
result = AdminTask.updateIdMgrLDAPEntityType('[-id ' + vmmRepositoryID + ' -name Group -objectClasses ' + ldapGroupOC + ' -searchBases  -searchFilter (objectClass=' + ldapGroupOC + ')]')
 
print 'defining LDAP user search filter for ' + vmmRepositoryID
result = AdminTask.updateIdMgrLDAPEntityType('[-id ' + vmmRepositoryID + ' -name PersonAccount -objectClasses ' + ldapUserOC + ' -searchBases  -searchFilter (objectClass=' + ldapUserOC + ')]')
 
print 'defining LDAP group membership attribute, and scope ' + vmmRepositoryID
result = AdminTask.setIdMgrLDAPGroupConfig('[-id ' + vmmRepositoryID + ' -name ' + ldapMembershipAttribute + ' -scope ' + ldapMembershipScope + ']')
 
print 'defining LDAP group member attribute, and scope ' + vmmRepositoryID
result = AdminTask.updateIdMgrLDAPGroupMemberAttr('[-id ' + vmmRepositoryID + ' -name ' + ldapMemberAttribute + ' -objectClass ' + ldapGroupOC + ' -scope ' + ldapMemberScope + ']')
 
print '***** saving configuration *****'
result = AdminConfig.save()
 
print 'adding repository baseDN ' + ldapBaseDN + ' to WAS VMM baseDN ' + vmmBaseDN
result = AdminTask.addIdMgrRepositoryBaseEntry('[-id ' + vmmRepositoryID + ' -name ' + ldapBaseDN + ' -nameInRepository ' + vmmBaseDN + ']')
 
print 'adding WAS VMM base DN ' + vmmBaseDN + ' to realm'
result = AdminTask.addIdMgrRealmBaseEntry('[-name defaultWIMFileBasedRealm -baseEntry ' + vmmBaseDN + ']')
 
print 'setting realm primary ID to ' + primaryAdminId
result = AdminTask.configureAdminWIMUserRegistry('[-autoGenerateServerId true -primaryAdminId ' + primaryAdminId + ' -serverId ' + serverId + ' -serverIdPassword ' + serverIdPassword + ' -ignoreCase true -customProperties  -verifyRegistry false ]')
 
print 'validate realm administrator'
result = AdminTask.validateAdminName('[-registryType WIMUserRegistry -adminUser ' + primaryAdminId + ' ]')
 
print '***** saving configuration *****'
result = AdminConfig.save()
 
print 'renaming realm to ' + vmmRealmID
result = AdminTask.renameIdMgrRealm('[-name defaultWIMFileBasedRealm -newName ' + vmmRealmID + ']')
 
#print 'disable realm verification'
#result = AdminTask.configureAdminWIMUserRegistry('[-realmName ' + vmmRealmID + ' -verifyRegistry false ]')
 
#print 'set realm server primary ID'
#result = AdminTask.configureAdminWIMUserRegistry('[-autoGenerateServerId true -primaryAdminId ' + primaryAdminId + ' -ignoreCase true -customProperties  -verifyRegistry false ]')
 
#print 'validate primary ID'
#result = AdminTask.validateAdminName('[-registryType WIMUserRegistry -adminUser ' + primaryAdminId + ' ]')
 
print 'set current realm definition to Federated repositories'
result = AdminTask.configureAdminWIMUserRegistry('[-realmName ' + vmmRealmID + ' -verifyRegistry true ]')
 
print 'allow WAS to run if repository is unavailable'
result = AdminTask.updateIdMgrRealm('[-name ' + vmmRealmID + ' -allowOperationIfReposDown true]')
 
print '*** saving configuration ***'
result = AdminConfig.save()
 
print "delete file based repository"
result = AdminTask.deleteIdMgrRealmBaseEntry('[-name ' + vmmRealmID + ' -baseEntry o=defaultWIMFileBasedRealm]')
 
print "*** saving configuration ***"
result = AdminConfig.save()
 
print 'set active user reposity to WIM'
result = AdminTask.setAdminActiveSecuritySettings('-activeUserRegistry WIMUserRegistry')
 
print 'enabling global, and administrative security'
result = AdminTask.setAdminActiveSecuritySettings('-enableGlobalSecurity true')
 
print 'enabling application security'
result = AdminTask.setAdminActiveSecuritySettings('-appSecurityEnabled true')
 
print 'disabling java 2 security'
result = AdminTask.setAdminActiveSecuritySettings('-enforceJava2Security false')
 
print '***** saving configuration *****'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -f /tmp/configureVMM.py
```

**Server: was855-1**

#### Restart deployment manager

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
```

**Server: was855-1**

```
cat > /tmp/mapGroupToAllRoles.py << EOF
def printUsage():
    print ''
    print 'Usage: \$WAS_HOME/bin/wsadmin -lang jython'
    print '[-profileName profilename]'
    print '[-user username] [-password password]'
    print '-f /tmp/mapGroupToAllRoles.py'
    print '"<realm name>" "<group RDN>" "<group DN>"'
    print '      $WAS_HOME         is the installation directory for WebSphere'
    print '                         Application Server'
    print '      profilename       is the WebSphere Application Server profile'
    print '      username          is the WebSphere Application Server'
    print '                         user'
    print '      password          is the user password'
    print '      <realm name>      is the VMM realm name'
    print '      <group RDN value> is group relative distinguished name value'
    print '      <group DN value>  is group full distinguished name'
    print ''
    print 'Sample:'
    print '===================================================================='
    print '/opt/IBM/WebSphere/AppServer/bin/wsadmin.sh -lang jython'
    print ' -profileName Dmgr01 -user wasadmin -password passw0rd' 
    print ' -f "/tmp/configureLTPA.py" "ldap.example.com:636"'
    print ' "wasadmins" "cn=wasadmins,ou=groups,o=example"'
    print '===================================================================='
    print ''

if not (len(sys.argv) == 3):
   sys.stderr.write('Invalid number of arguments\n')
   printUsage()
   sys.exit(101)

realmName = sys.argv[0]
groupID = sys.argv[1]
groupDN = sys.argv[2]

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
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/mapGroupToAllRoles.py "ldap.example.com:636" "wasadmins" "cn=wasadmins,ou=groups,o=example"
```

### Creating application server node

**Server: was855-1, was855-2**

#### Create Application Server profile

Its important that when you create a new node, that the cell name is not the same as the DMGR cell name, or the federation will fail. So just do as below, and make the cell name, the same as the node name.

```
/opt/IBM/WebSphere/AppServer/bin/manageprofiles.sh -create -templatePath /opt/IBM/WebSphere/AppServer/profileTemplates/default/ -profileName AppSrv01 -nodeName ${HOSTNAME}Node01 -cellName ${HOSTNAME}Node01 -enableAdminSecurity false
```

**Server: was855-1**

#### Federate profile to DMGR cell

```
/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/addNode.sh was855-1.example.com -username wasadmin -password -includeapps -includebuses
```

**Server: was855-2**

#### Federate profile to DMGR cell

Don't include buses, and application of secondary nodes

```
/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/addNode.sh was855-1.example.com -username wasadmin -password
```

**Server: was855-1, was855-2**

#### Start application server

Node agents have already been started during federation

```
/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startServer.sh server1
```

## Installing IBM HTTP Server, IBM WebSphere Plugin, and WebSphere Customization Toolbox 8.5.5.2

**Server: ihs855-1, ihs855-2**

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

**Server: ihs855-1, ihs855-2**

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

**Server: ihs855-1, ihs855-2**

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

**Server: ihs855-1 ihs855-2**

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
wasMachineHostname=was855-1.example.com
webServerConfigFile1=/opt/IBM/HTTPServer/conf/httpd.conf
webServerDefinition="webserver1"
webServerHostName=$HOSTNAME.dmz.example.com
webServerInstallArch="${ARCH}"
webServerPortNumber="80"
webServerSelected=ihs
webServerType="IHS"
EOF

/opt/IBM/WebSphere/Toolbox/WCT/wctcmd.sh -tool pct -defLocPathname /opt/IBM/WebSphere/Plugins -defLocName /opt/IBM/WebSphere/Plugins/config/webserver1 -createDefinition -response /tmp/configure_ihs_responsefile.txt
```

### Adding additional IHS configuration

**Server: ihs855-1 ihs855-2**

#### Add typical configuration to IHS

```
cat > /opt/IBM/HTTPServer/conf/httpd.conf.include << EOF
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

    # And explicitly disable all other SSL protocols
    SSLProtocolDisable SSLv2 SSLv3 TLSv1 TLSv11

    # Allow only TLSv1.2 ciphers
    SSLCipherSpec TLSv12

    # Guarantee HTTPS for 1 Year including Sub Domains 
    # Ref: https://itigloo.com/security/how-to-configure-http-strict-transport-security-hsts-on-apache-nginx/
    Header always set Strict-Transport-Security "max-age=31536000; 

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

**Server: ihs855-1 ihs855-2**

#### Create SSL keystores

```
/opt/IBM/HTTPServer/bin/gskcmd -keydb -create -db /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -pw passw0rd -type cms -stash
/opt/IBM/HTTPServer/bin/gskcmd -cert -add -db /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -pw passw0rd -type cms -label example-ca -file /net/main/srv/common-setup/ssl/cacert.pem -format ascii -trust enable
/opt/IBM/HTTPServer/bin/gskcmd -cert -import -db /net/main/srv/common-setup/ssl/$HOSTNAME.dmz.example.com-cert.p12 -target /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -pw passw0rd -target_pw passw0rd -type pkcs12 -label $HOSTNAME.dmz.example.com -target_type cms
/opt/IBM/HTTPServer/bin/gskcmd -cert -setdefault -db /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -label $HOSTNAME.dmz.example.com -pw passw0rd -type cms
```

##### List certificates in keystore

```
/opt/IBM/HTTPServer/bin/gskcmd -cert -list -db /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -pw passw0rd -type cms
```

##### Updating renewed certificate:

```
/opt/IBM/HTTPServer/bin/gskcmd -cert -receive -db /opt/IBM/HTTPServer/conf/$HOSTNAME.dmz.example.com.kdb -file "/net/main/srv/common-setup/ssl/$HOSTNAME.dmz.example.com-cert.pem" -pw passw0rd -type kdb -format ascii -default_cert yes
```

**Server: ihs855-1 ihs855-2**

#### Create custom 500 status page

```
cat > /opt/IBM/HTTPServer/htdocs/500.html << EOF
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd"><html>    <head> <title>IBM Portal is currently unavailable</title>    </head>    <body> <p><i>Dear User</i></p>        <p><b>Right now IBM Portal is shutdown.</b></p> <p>This may be because APPLICATION has been taken down for maintenance purposes or because we are experiencing an error with APPLICATION at the moment.</p>        <p><em>We are very sorry for the inconvenience, and we do hope APPLICATION will be up again soon.</em></p>    </body></html>
EOF
```

**Server: ihs855-1 ihs855-2**

#### Change document root page to redirect to snoop

```
mv /opt/IBM/HTTPServer/htdocs/index.html /opt/IBM/HTTPServer/htdocs/ihs-index.html
cat > /opt/IBM/HTTPServer/htdocs/index.html << EOF
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd"><html>    <head> <title>Redirecting to snoop</title> <meta http-equiv="REFRESH" content="0;URL=/snoop">    </head>    <body> <script type="text/javascript">     window.opener = null; </script>    </body></html>
EOF
```

**Server: ihs855-1 ihs855-2**

#### Set up a nice favicon

`wget -O /opt/IBM/HTTPServer/htdocs/favicon.ico `[`http://www.ibm.com/favicon.ico`](http://www.ibm.com/favicon.ico) 

**Server: ihs855-1 ihs855-2**

#### Restarting IHS

```
/opt/IBM/HTTPServer/bin/apachectl restart
/opt/IBM/HTTPServer/bin/adminctl restart
```

### Adding IHS to WAS Cell

**Server: was855-1**

#### Registering IHS

```
WEBSERVER_PREFIX="ihs855"
for i in {1,2}; do
  cat > /tmp/create-${WEBSERVER_PREFIX}-${i}-webserver.py << EOF
result = AdminTask.createUnmanagedNode('[-nodeName ${WEBSERVER_PREFIX}-${i}UnmanagedNode -hostName ${WEBSERVER_PREFIX}-${i}.dmz.example.com -nodeOperatingSystem linux]')
AdminTask.createWebServer('${WEBSERVER_PREFIX}-${i}UnmanagedNode', '[-name webserver1 -templateName IHS -serverConfig [-webPort 80 -serviceName -webInstallRoot /opt/IBM/HTTPServer -webProtocol HTTP -configurationFile -errorLogfile -accessLogfile -pluginInstallRoot /opt/IBM/WebSphere/Plugins -webAppMapping ALL] -remoteServerConfig [-adminPort 8008 -adminUserID ihsadmin -adminPasswd passw0rd -adminProtocol HTTP]]') 
result = AdminConfig.save()
EOF
  /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/create-${WEBSERVER_PREFIX}-${i}-webserver.py
done
```

**Server: was855-1**

#### WAS, and IHS post configuration

```
WEBSERVER_PREFIX="ihs855"
cat > /tmp/create-virtualhosts-and-ihs-servertimeout.py << EOF
cell = AdminControl.getCell()
result = AdminConfig.create('HostAlias', AdminConfig.getid('/Cell:' + cell + '/VirtualHost:default_host/'), '[[port "80"] [hostname "*"]]')
result = AdminConfig.create('HostAlias', AdminConfig.getid('/Cell:' + cell + '/VirtualHost:default_host/'), '[[port "443"] [hostname "*"]]')
webserverPluginSettingsIds = AdminConfig.list('WebserverPluginSettings').splitlines()
for webserverPluginSettingsId in webserverPluginSettingsIds:
  serverIOTimeout = AdminConfig.showAttribute(webserverPluginSettingsId, 'ServerIOTimeout')
  print "modifying ServerOITimeout from " + serverIOTimeout + " to 0"
  result = AdminConfig.modify(webserverPluginSettingsId, '[[ServerIOTimeout "0"]]')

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

## Final configuration

### Enable verbose garbage collection                                                                                                            

The benefit for enabling verbose GC is so massive that the relatively low cost makes it very well worth to enable by default.

**Server: was855-1**

```
cat > /tmp/enable-verbose-gc.py << EOF
nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    result = AdminTask.setJVMProperties('[-nodeName ' + nodeName + ' -serverName ' + serverName + ' -verboseModeGarbageCollection true ]') 

print '*** saving configuration ***'
result = AdminConfig.save()
 
print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node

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
    for server in servers:
      print 'starting ' + nodeName + '/' + serverName
      serverName = AdminConfig.showAttribute(server, 'name')
      print AdminControl.startServer(serverName, nodeName)
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -username wasadmin -password passw0rd -f /tmp/enable-verbose-gc.py
```

### Tuning

**Server: was855-1**

#### Enable dynamic cache on application servers

```
cat > /tmp/enable-dyncache.py << EOF
managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  print 'iterating through all servers in node ' + managedNodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    serverClusterName = AdminConfig.showAttribute(server, 'clusterName')
    serverId = AdminConfig.getid('/Node:' + managedNodeName + '/Server:' + serverName)
    dynamicCache = AdminConfig.list('DynamicCache', serverId)
    print 'modifying dynamic cache ' + dynamicCache
    result = AdminConfig.modify(dynamicCache, [['enableCacheReplication', 'true'], ['replicationType', 'NONE'], ['enable', 'true'], ['cacheSize', '3000']])
    drssettings = AdminConfig.showAttribute(dynamicCache, 'cacheReplication')
    if drssettings == None:
      print 'creating DRSSettings for cacheReplication on dynamic cache ' + dynamicCache
      result = AdminConfig.create('DRSSettings', dynamicCache, [['messageBrokerDomainName', serverClusterName ]])
    else:
      print 'setting DRSSettings for cacheReplication on dynamic cache ' + dynamicCache
      result = AdminConfig.modify(drssettings, [['messageBrokerDomainName', serverClusterName ]])

print '*** saving configuration ***'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/enable-dyncache.py
```

**Server: was855-1**

#### Enable dynamic cache disk cache

```
cat > /tmp/dyncache-diskcache.py << EOF
managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  print 'iterating through all servers in node ' + managedNodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    serverId = AdminConfig.getid('/Node:' + managedNodeName + '/Server:' + serverName)
    dynamicCache = AdminConfig.list('DynamicCache', serverId)
    print 'enabling dynamic cache disk cache on ' + dynamicCache
    result = AdminConfig.modify(dynamicCache, [['enableDiskOffload', 'true'], ['diskCacheEntrySizeInMB', '0'], ['diskCacheSizeInGB', '0'], ['pushFrequency', '1'], ['diskCacheCleanupFrequency', '0'], ['diskCacheSizeInEntries', '0']]) 

print '*** saving configuration ***'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/dyncache-diskcache.py
```

**Server: was855-1**

#### Enable additional server tuning

```
cat > /tmp/tune-servers.py << EOF
sessionMaximum = '10000'
sessionTimeout = '10'
threadpoolWebContainer = '50'
transactionLifetimeTimeout = '600'

def setSessionTuning(server, timeout, inMemorySessions):
  print 'setting session timeout to ' + timeout + ' minutes and max in memory session count to ' + inMemorySessions + ' on ' + server
  tuningParams = AdminConfig.list('TuningParams', server)
  AdminConfig.modify(tuningParams, [['invalidationTimeout', timeout], ['maxInMemorySessionCount', inMemorySessions]])

def setWebcontainerThreadpoolTuning(server, size):
  threadPools = AdminConfig.list('ThreadPool', server).splitlines()
  for threadPool in threadPools:
    if AdminConfig.showAttribute(threadPool, 'name') == 'WebContainer':
      print 'setting web container thread pool for ' + server + ' to maximumSize ' + size
      AdminConfig.modify(threadPool, [['maximumSize', size]])

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    setSessionTuning(server, sessionTimeout, sessionMaximum)
    setWebcontainerThreadpoolTuning(server, threadpoolWebContainer)
    print 'enabling starting WAS components as needed on ' + server
    AdminConfig.modify(server, '[[provisionComponents true]]')
    print 'enabling servlet caching on ' + server
    AdminConfig.modify(AdminConfig.list('WebContainer', server), '[[enableServletCaching true]]')
    print 'enabling portlet fragment caching on ' + server
    AdminConfig.modify(AdminConfig.list('PortletContainer', server), '[[enablePortletCaching true]]')
    print 'setting transaction timeout to ' + transactionLifetimeTimeout + ' on ' + server
    AdminConfig.modify(AdminConfig.list('TransactionService', server), '[[totalTranLifetimeTimeout ' + transactionLifetimeTimeout + ']]')
print '+++ saving configuration +++'
result = AdminConfig.save()
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
print 'synchronizing nodes'
result = AdminControl.invoke(dmgr, 'syncActiveNodes', '[false]')
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/tune-servers.py
```

**Server:**

#### Increase JVM HEAP Sizes

```
cat > /tmp/set-jvm-heaps.py << EOF
import re

dmgrHeapSizeMax='1024'
dmgrHeapSizeMin='300'
naHeapSizeMax='1024'
naHeapSizeMin='300'
wasHeapSizeMax='2048'
wasHeapSizeMin='2048'
wasJvmNurserySize='1024'

def setJavaVirtualMachineProperty(server, property):
  print 'setting JVM property on ' + server
  javaVirtualMachine = AdminConfig.list('JavaVirtualMachine', server)
  AdminConfig.modify(javaVirtualMachine, property)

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
  dmgrs = AdminTask.listServers('[-serverType DEPLOYMENT_MANAGER -nodeName ' + nodeName + ']').splitlines()
  for dmgr in dmgrs:
    setJavaVirtualMachineProperty(dmgr, [['initialHeapSize', dmgrHeapSizeMin], ['maximumHeapSize', dmgrHeapSizeMax], ['verboseModeGarbageCollection', 'false']])
  nodeagents = AdminTask.listServers('[-serverType NODE_AGENT -nodeName ' + nodeName + ']').splitlines()
  for nodeagent in nodeagents:
    setJavaVirtualMachineProperty(nodeagent, [['initialHeapSize', naHeapSizeMin], ['maximumHeapSize', naHeapSizeMax], ['verboseModeGarbageCollection', 'false']])
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    setJavaVirtualMachineProperty(server, [['initialHeapSize', wasHeapSizeMin], ['maximumHeapSize', wasHeapSizeMax]])
    setJvmGenericArguements(nodeName, serverName, '-Xmn' + wasJvmNurserySize + 'M')
print '+++ saving configuration +++'
result = AdminConfig.save()
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
print 'synchronizing nodes'
result = AdminControl.invoke(dmgr, 'syncActiveNodes', '[false]')
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/set-jvm-heaps.py
```

**Server: was855-1**

#### Increase size of WebSphere Plugin ESI Cache, and allow edge cache invalidation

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
    print 'enable ESI edge cache invalidation for ' + webserver
    result = AdminConfig.modify(pluginProperties, [['ESIInvalidationMonitor', 'true' ]])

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

**Server:**

#### Install dynamic cache ESI application to allow cache invalidations on WebSphere Plugin

```
cat > /tmp/install-DynaCacheEsi.ear.py << EOF

import os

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

result = AdminApp.install(os.environ['WAS_HOME'] + '/installableApps/DynaCacheEsi.ear', '[ -appname DynaCacheEsi -MapModulesToServers [[ DynaCacheEsi DynaCacheEsi.war,WEB-INF/web.xml ' + mapModulesToServers + ' ]]]' )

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

print 'starting DynaCacheEsi'
applicationManagers=AdminControl.queryNames('type=ApplicationManager,process=*,*').splitlines()
for applicationManager in applicationManagers:
  result = AdminControl.invoke(applicationManager, 'startApplication','[DynaCacheEsi]')
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f install-DynaCacheEsi.ear.py
```

### Security Hardening

**Server: was855-1**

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

**Server: was855-1**

#### Use HTTP forwarding proxy server for outgoing connections

```
cat > /tmp/set-http-proxy.py << EOF
import re

wasJvmHttpProxyHost='cache.example.com'
wasJvmHttpProxyPort='3128'
wasJvmHttpNonProxyHosts='localhost|127.0.0.1|*.example.com|*.example.lan'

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
    setJvmCustomProperties(server, [[['name', 'http.proxyHost'], ['value', wasJvmHttpProxyHost]]])
    setJvmCustomProperties(server, [[['name', 'http.proxyPort'], ['value', wasJvmHttpProxyPort]]])
    setJvmCustomProperties(server, [[['name', 'http.nonProxyHosts'], ['value', wasJvmHttpNonProxyHosts]]])
    setJvmCustomProperties(server, [[['name', 'https.proxyHost'], ['value', wasJvmHttpProxyHost]]])
    setJvmCustomProperties(server, [[['name', 'https.proxyPort'], ['value', wasJvmHttpProxyPort]]])
    setJvmCustomProperties(server, [[['name', 'https.nonProxyHosts'], ['value', wasJvmHttpNonProxyHosts]]])
    setJvmCustomProperties(server, [[['name', 'ftp.proxyHost'], ['value', wasJvmHttpProxyHost]]])
    setJvmCustomProperties(server, [[['name', 'ftp.proxyPort'], ['value', wasJvmHttpProxyPort]]])
    setJvmCustomProperties(server, [[['name', 'ftp.nonProxyHosts'], ['value', wasJvmHttpNonProxyHosts]]])

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/set-http-proxy.py
```

**Server: was855-1**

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

**Server: was855-1 was855-2**

#### Changing to run WAS servers as runtime user

Create user and group

```
groupadd -r was
useradd -c "IBM WebSphere Application Server runtime user" -g was -m -s /bin/false -r was
```

Change limits configuration from root to was

```
sed -i 's/root             /was              /g' /etc/security/limits.conf
```

**Server: was855-1**

Changing JVM runtime user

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

**Server: was855-1**

Make a full synchronization of cell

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

**Server: was855-1, was855-2**

Stop nodeagent, and servers

```
/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers
```

**Server: was855-1**

Stop DMGR

```
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd
```

**Server: was855-1**

Changing filesystem permissions for dmgr node

```
chown -R was:was /opt/IBM/WebSphere/AppServer/profiles/Dmgr01
```

**Server: was855-1, was855-2**

Changing filesystem permissions for WebSphere Portal nodes

```
chown -R was:was /opt/IBM/WebSphere/AppServer/profiles/AppSrv01
```

**Server: was855-1**

Start DMGR

```
su - was -s /bin/sh -c /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh
```

**Server: was855-1, was855-2**

Start nodeagent

```
su - was -s /bin/sh -c /opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startNode.sh
```

**Server: was855-1**

#### Preventing cross-site scripting

##### WebSphere Application Server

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

**Server: ihs855-1, ihs855-2**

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

# Prevent access to snoop
<Location /snoop>
    Order deny,allow
    Deny from all
    Allow from 172.16.226.0/24 172.16.227.0/24 10.0.124.1/32 10.0.124.2/32 10.8.1.0/24
</Location>
EOF

echo "Include conf/httpd-sechard.conf.include" >> /opt/IBM/HTTPServer/conf/httpd.conf
```

Also add the following to \<VirtualHost \*:443\> in **/opt/IBM/HTTPServer/conf/httpd.conf.include**:

```
    <IfModule mod_headers.c>
      Header edit Set-Cookie ^(.*)\$ \$1;HttpOnly;Secure
    </IfModule>
```

**Server: ihs855-1 ihs855-2**

Please keep in mind that if you are going to force users to use HTTPS, then you need to change **/opt/IBM/HTTPServer/conf/httpd-xss.conf.include**:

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

**Server: was855-1**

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

**Server: was855-1**

#### Enforce SSL traffic between WebSphere Plugin, and WAS

```
cat > /tmp/configurePluginCustomProperties.py << EOF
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
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/configurePluginCustomProperties.py"
```

**Server: ihs855-1, ihs855-2**

#### Enable SSL on IHS Administration Server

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

**Server: was855-1**

#### Configure WAS to communicate with IHS Administration Server using HTTPS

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

## Audit logging, logging level, and log management

### Change JVM log rotation

**Server: was855-1**

#### Set logs to rotate at midnight, rather than by size

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/changeServerLogRotation.py"
def configureJvmLog(server):
  logtypes = ['outputStreamRedirect','errorStreamRedirect']
  for logtype in logtypes:
    log = AdminConfig.showAttribute(server, logtype)
    reult = AdminConfig.modify(log, [['baseHour', 24],['maxNumberOfBackupFiles', 30],['rolloverPeriod', 24],['rolloverType', 'TIME']])
    print AdminConfig.show(log)
    print '------------------------------------------------------------------------------'

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    print '------------------------------------------------------------------------------'
    print server
    print '------------------------------------------------------------------------------'
    configureJvmLog(server)
  nodeagents = AdminTask.listServers('[-serverType NODE_AGENT -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    print '------------------------------------------------------------------------------'
    print server
    print '------------------------------------------------------------------------------'
    configureJvmLog(server)
  dmgrs = AdminTask.listServers('[-serverType DEPLOYMENT_MANAGER -nodeName ' + nodeName + ']').splitlines()
  for dmgr in dmgrs:
    print '------------------------------------------------------------------------------'
    print dmgr
    print '------------------------------------------------------------------------------'
    configureJvmLog(dmgr)

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/changeServerLogRotation.py"
```

**Server: was855-1**

#### Reset log rotation to default (if desired)

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/changeServerLogRotation.py"
def configureJvmLog(server):
  logtypes = ['outputStreamRedirect','errorStreamRedirect']
  for logtype in logtypes:
    log = AdminConfig.showAttribute(server, logtype)
    reult = AdminConfig.modify(log, [['maxNumberOfBackupFiles', 5],['rolloverSize', 1],['rolloverType', 'SIZE']])
    print AdminConfig.show(log)
    print '------------------------------------------------------------------------------'

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    print '------------------------------------------------------------------------------'
    print server
    print '------------------------------------------------------------------------------'
    configureJvmLog(server)
  nodeagents = AdminTask.listServers('[-serverType NODE_AGENT -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    print '------------------------------------------------------------------------------'
    print server
    print '------------------------------------------------------------------------------'
    configureJvmLog(server)
  dmgrs = AdminTask.listServers('[-serverType DEPLOYMENT_MANAGER -nodeName ' + nodeName + ']').splitlines()
  for dmgr in dmgrs:
    print '------------------------------------------------------------------------------'
    print dmgr
    print '------------------------------------------------------------------------------'
    configureJvmLog(dmgr)

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/changeServerLogRotation.py"
```

### Change JVM trace level, and log

**Server: was855-1**

#### Set both runtime, and startup trace specification

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/changeJvmTrace.py"

startupLevel = '*=info: com.ibm.portal.puma.*=all: com.ibm.ws.wssecurity.*=all: com.ibm.ws.security.*=all'
runtimeLevel = startupLevel

def configureTraceLog(server,number,size):
  print 'setting trace file, and rotation size on ' + server
  traceService = AdminConfig.list('TraceService', server)
  traceLog = AdminConfig.showAttribute(traceService, 'traceLog')
  result = AdminConfig.modify(traceLog, [['maxNumberOfBackupFiles',number],['rolloverSize',size]])
  print 'show trace log settings'
  print AdminConfig.show(traceLog)
  print '------------------------------------------------------------------------------'

def configureJvmStartupTrace(server,level):
  print 'setting startup trace specification for ' + server
  traceService = AdminConfig.list('TraceService', server)
  reult = AdminConfig.modify(traceService, [['startupTraceSpecification',level]])

def configureJvmRuntimeTrace(server,level):
  serverName = AdminConfig.showAttribute(server, 'name')
  print 'setting runtime trace specification for ' + server
  traceServiceCompleteObjectName = AdminControl.completeObjectName('type=TraceService,process=' + serverName + ',*')
  reult = AdminControl.setAttribute(traceServiceCompleteObjectName, 'traceSpecification', level)

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    print '------------------------------------------------------------------------------'
    print server
    print '------------------------------------------------------------------------------'
    configureTraceLog(server,"10","50")
    print '------------------------------------------------------------------------------'
    configureJvmStartupTrace(server,startupLevel)
    print '------------------------------------------------------------------------------'
    configureJvmRuntimeTrace(server,runtimeLevel)

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/changeJvmTrace.py"
```

**Server: was855-1**

#### Reset trace level, and log settings

```
cat > /tmp/resetTraceLog.py << EOF

level = '*=info'

def configureTraceLog(server,number,size):
  print 'setting trace file, and rotation size on ' + server
  traceService = AdminConfig.list('TraceService', server)
  traceLog = AdminConfig.showAttribute(traceService, 'traceLog')
  result = AdminConfig.modify(traceLog, [['maxNumberOfBackupFiles',number],['rolloverSize',size]])
  print 'show trace log settings'
  print AdminConfig.show(traceLog)
  print '------------------------------------------------------------------------------'

def configureJvmStartupTrace(server,level):
  print 'setting startup trace specification for ' + server
  traceService = AdminConfig.list('TraceService', server)
  reult = AdminConfig.modify(traceService, [['startupTraceSpecification',level]])

def configureJvmRuntimeTrace(server,level):
  serverName = AdminConfig.showAttribute(server, 'name')
  print 'setting runtime trace specification for ' + server
  traceServiceCompleteObjectName = AdminControl.completeObjectName('type=TraceService,process=' + serverName + ',*')
  result = AdminControl.setAttribute(traceServiceCompleteObjectName, 'traceSpecification', level)

nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  print 'iterating through all servers in node ' + nodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
        print '------------------------------------------------------------------------------'
        print server
        print '------------------------------------------------------------------------------'
        configureTraceLog(server,"3","20")
        print '------------------------------------------------------------------------------'
        configureJvmStartupTrace(server,level)
        print '------------------------------------------------------------------------------'
        configureJvmRuntimeTrace(server,level)

print '+++ saving configuration +++'
result = AdminConfig.save()
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
print 'synchronizing nodes'
result = AdminControl.invoke(dmgr, 'syncActiveNodes', '[false]')
EOF

su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/configure-jvmlog.py"
```

### Change JVM log location

**Server: was855-1, was855-2**

#### Create new log directories

```
mkdir -p /var/log/was/was855-1Cell01
chown -R was:was /var/log/was/was855-1Cell01
```

**Server: was855-1**

#### Update WAS variables with new log directories

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/changeServerLogLocation.py"
cell = AdminControl.getCell()
nodes = AdminTask.listNodes().splitlines()
for node in nodes:
  nodeId = AdminConfig.getid('/Node:' + node + '/')
  variableSubstitutionEntries = AdminConfig.list('VariableSubstitutionEntry',nodeId).splitlines()
  variableSubstitutionEntryNameFound = 'false'
  for variableSubstitutionEntry in variableSubstitutionEntries:
    variableSubstitutionEntryName = AdminConfig.showAttribute(variableSubstitutionEntry, 'symbolicName')
    if variableSubstitutionEntryName == 'WAS_NODE_NAME':
      variableSubstitutionEntryNameFound = 'true'
    if variableSubstitutionEntryName == 'LOG_ROOT':
      print 'Modifying variable: ' + variableSubstitutionEntryName + ', value: /var/log/was/\${WAS_CELL_NAME}/\${WAS_NODE_NAME} on node: ' + node
      result = AdminConfig.modify(variableSubstitutionEntry, [['value', '/var/log/was/\${WAS_CELL_NAME}/\${WAS_NODE_NAME}']])
    if variableSubstitutionEntryName == 'SERVER_LOG_ROOT':
      print 'Modifying variable: ' + variableSubstitutionEntryName + ', value: \${LOG_ROOT}/\${WAS_SERVER_NAME} on node: ' + node
      result = AdminConfig.modify(variableSubstitutionEntry, [['value', '\${LOG_ROOT}/\${WAS_SERVER_NAME}']])
  print "ensure that all nodes have a WAS_NODE_NAME variable"
  if variableSubstitutionEntryNameFound == 'false':
    print "creating variable WAS_NODE_NAME=" + node
    result = AdminConfig.create('VariableSubstitutionEntry', '(cells/' + cell + '/node/' + node + '|variables.xml#VariableMap_1)', '[[symbolicName "WAS_NODE_NAME"] [value "' + node + '"]]') 
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/changeServerLogLocation.py"
```

### Change dump directory

By default the WAS java write HEAP, java core, and system dumps to the profile root directory. But this can be a bit of a problem as dump can be quite large, and dumping multiple times can fill up your partition. So its a good idea to specify another directory, where you know that you have plenty of space, for instance the log file directory - i.e. `'${SERVER_LOG_ROOT}'` - or some dedicated partition like **/dumps**.

**Server: was855-1**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/changeDumpDir.py"
managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  print 'iterating through all servers in node ' + managedNodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    javaProcessDef = AdminConfig.list('JavaProcessDef', server)
    print 'Setting heapdump properties on ' + serverName
    result = AdminConfig.modify(javaProcessDef, [['environment', [[['name', 'IBM_COREDIR'], ['value', '${SERVER_LOG_ROOT}']]]]])
    result = AdminConfig.modify(javaProcessDef, [['environment', [[['name', 'IBM_HEAPDUMPDIR'], ['value', '${SERVER_LOG_ROOT}']]]]])
    result = AdminConfig.modify(javaProcessDef, [['environment', [[['name', 'IBM_JAVACOREDIR'], ['value', '${SERVER_LOG_ROOT}']]]]])

print '*** saving configuration ***'
result = AdminConfig.save()
 
print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node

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
    for server in servers:
      print 'starting ' + nodeName + '/' + serverName
      serverName = AdminConfig.showAttribute(server, 'name')
      print AdminControl.startServer(serverName, nodeName)
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/changeDumpDir.py"
```

### Enable WAS security auditing

Ref http://www.ibm.com/support/knowledgecenter/SSAW57_8.5.5/com.ibm.websphere.nd.multiplatform.doc/ae/rsec_sa_event_types.html

**Server: was855-1**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/configure_security_auditing.py"
newAuditNotification = 'catchAllNotification'
newAuditFactoryName = 'catchAllAuditEventFactory'
newAuditEmitter = 'catchAllAuditLog'
newAuditFilterName = 'catchAllFilter'
primaryAdminId = 'uid=wasadmin,ou=users,o=example'

import re

def stringToList(str):
  str = re.sub('^\[\[','[',str)
  str = re.sub('^\[\[','[',str) 
  str = re.sub('\]\]$',']',str) 
  str = re.findall(r'\[([^]]*)\]',str)
  lst = []
  for strPair in str:
    lst.append(strPair.split(' '))
  return lst

print 'disabling audit notification monitor'
auditNotificationMonitors = AdminTask.listAuditNotificationMonitors()
auditNotificationMonitorAttributes = stringToList(auditNotificationMonitors)
for auditNotificationMonitorAttributePair in auditNotificationMonitorAttributes:
  if ( auditNotificationMonitorAttributePair[0] == 'monitorRef' ):
    result = AdminTask.modifyAuditNotificationMonitor('[-monitorRef ' + auditNotificationMonitorAttributePair[1] + ' -enable false ]')
    result = AdminTask.deleteAuditNotificationMonitorByRef('-monitorRef ' + auditNotificationMonitorAttributePair[1] + ']') 

print 'disable security auditing'
result = AdminTask.modifyAuditPolicy('[-auditEnabled false -auditPolicy NOWARN -verbose false ]') 

print 'delete existing audit notification ' + newAuditNotification
auditNotifications = AdminTask.listAuditNotifications().splitlines()
for auditNotification in auditNotifications:
  auditNotificationAttributes = stringToList(auditNotification)
  auditNotificationAttributeDict = {}
  for auditNotificationAttributePair in auditNotificationAttributes:
    auditNotificationAttributeDict[auditNotificationAttributePair[0]] = auditNotificationAttributePair[1]
  if ( auditNotificationAttributeDict['name'] == newAuditNotification ):
    result = AdminTask.deleteAuditNotification('[-notificationRef ' + auditNotificationAttributeDict['notificationRef'] + ']') 

print 'delete existing audit notification ' + newAuditNotification
auditNotificationRefs = AdminTask.getAuditNotificationRef().splitlines()
for auditNotificationRef in auditNotificationRefs:
  auditNotification = AdminTask.getAuditNotification('[-notificationRef ' + auditNotificationRef + ']')
  auditNotificationAttributes = stringToList(auditNotification)
  for auditNotificationAttributePair in auditNotificationAttributes:
    if ( auditNotificationAttributePair[0] == 'name' ):
      if ( auditNotificationAttributePair[1] == newAuditNotification ):
        AdminTask.deleteAuditNotification('[-notificationRef ' + auditNotificationRef + ']') 

print 'delete old existing audit event factory ' + newAuditFactoryName
auditEventFactories = AdminTask.listAuditEventFactories()
auditEventFactories = re.sub('\n',' ',auditEventFactories)
auditEventFactories = re.sub('\s\[\[name',',[[name',auditEventFactories)
auditEventFactories = auditEventFactories.split(',')
for auditEventFactory in auditEventFactories:
  auditEventFactoryAttributePairs = stringToList(auditEventFactory)
  for auditEventFactoryAttributePair in auditEventFactoryAttributePairs:
    if ( auditEventFactoryAttributePair[0] == 'name' ):
      if ( auditEventFactoryAttributePair[1] == newAuditFactoryName ):
        result = AdminTask.deleteAuditEventFactoryByName('[-uniqueName ' + newAuditFactoryName + ']')

print 'delete existing audit emitter ' + newAuditEmitter
auditEmitters = AdminTask.listAuditEmitters()
auditEmitters = re.sub('\n',' ',auditEmitters)
auditEmitters = re.sub('\s\[\[name',',[[name',auditEmitters)
auditEmitters = auditEmitters.split(',')
for auditEmitter in auditEmitters:
  auditEmitterAttributePairs = stringToList(auditEmitter)
  for auditEmitterAttributePair in auditEmitterAttributePairs:
    if ( auditEmitterAttributePair[0] == 'name' ):
      if ( auditEmitterAttributePair[1] == newAuditEmitter ):
        result = AdminTask.deleteAuditEmitterByName('[-uniqueName ' + newAuditEmitter + ']') 

print 'delete existing audit filter: ' + newAuditFilterName
auditSpecifications = AdminTask.listAuditFiltersByRef().split()
for auditSpecification in auditSpecifications:
  auditFilterAttributes = AdminTask.getAuditFilter('[-filterRef ' + auditSpecification + ' ]')
  auditFilterAttributePairs = stringToList(auditFilterAttributes)
  for auditFilterAttributePair in auditFilterAttributePairs:
    if ( auditFilterAttributePair[0] == 'name' ):
      if ( auditFilterAttributePair[1] == newAuditFilterName ):
        result = AdminTask.deleteAuditFilterByRef('[-filterRef ' + auditSpecification + ']')

print '+++ saving configuration +++'
result = AdminConfig.save()

result = AdminConfig.reset()

print 'create new audit specification ' + newAuditFilterName
auditSpecification = AdminTask.createAuditFilter('[-name ' + newAuditFilterName + ' -outcome ERROR,WARNING,INFO,SUCCESS,FAILURE,REDIRECT,DENIED -eventType ADMIN_REPOSITORY_SAVE,SECURITY_SIGNING,SECURITY_RUNTIME_KEY,SECURITY_RUNTIME,SECURITY_RESOURCE_ACCESS,SECURITY_MGMT_RESOURCE,SECURITY_MGMT_REGISTRY,SECURITY_MGMT_PROVISIONING,SECURITY_MGMT_POLICY,SECURITY_MGMT_KEY,SECURITY_MGMT_CONFIG,SECURITY_MGMT_AUDIT,SECURITY_ENCRYPTION,SECURITY_AUTHZ,SECURITY_AUTHN_TERMINATE,SECURITY_AUTHN_MAPPING,SECURITY_AUTHN_DELEGATION,SECURITY_AUTHN_CREDS_MODIFY,SECURITY_AUTHN ]')

print 'create new audit service provider ' + newAuditEmitter
auditServiceProvider = AdminTask.createBinaryEmitter('[-uniqueName ' + newAuditEmitter + ' -className com.ibm.ws.security.audit.BinaryEmitterImpl -eventFormatterClass -fileLocation \$(LOG_ROOT) -maxFileSize 100 -maxLogs 100 -wrapBehavior WRAP -auditFilters ' + auditSpecification + ' ]')

print 'create new audit event factory ' + newAuditFactoryName
auditEventFactory = AdminTask.createAuditEventFactory('[-uniqueName ' + newAuditFactoryName + ' -className com.ibm.ws.security.audit.AuditEventFactoryImpl -provider ' + auditServiceProvider + ' -auditFilters ' + auditSpecification + ' ]')

print 'create new audit notification ' + newAuditNotification
wSNotification = AdminTask.createAuditNotification('[-notificationName ' + newAuditNotification + ' -sendEmail false -emailList  -logToSystemOut true ]')

print 'create new audit notification monitor AuditMonitor'
auditNotificationMonitor = AdminTask.createAuditNotificationMonitor('[-monitorName AuditMonitor -notificationRef ' + wSNotification + ' -enable true ]') 

print 'create new audit notification monitor ' + auditNotificationMonitor
result = AdminTask.modifyAuditNotificationMonitor('[-monitorRef ' + auditNotificationMonitor + ' -notificationRef ' + wSNotification + ' -enable true ]')

print 'enable auditing with ' + primaryAdminId + ' as auditor'
result = AdminTask.modifyAuditPolicy('[-auditEnabled true -auditPolicy WARN -auditorId ' + primaryAdminId + ' -verbose true ]')

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/configure_security_auditing.py"
```

### Enable High Performance Extensible Logging (HPEL)

IBM WAS recommends that you enable HPEL on production system. I suppose it have its advantages, but of all the clients that I've worked for only one tried it, and stopped again because it didn't give any real advantages. But I'll give some scripts on how to enable it in case someone finds it useful.

**Server: was855-1**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/enable_hpel.py"
def configureHpel(server,nodeName):
  serverName = AdminConfig.showAttribute(server, 'name')
  print '------------------------------------------------------------------------------'
  print 'enable HPEL on server ' + nodeName + '/' + serverName
  RASLoggingService = AdminConfig.getid('/Cell:' + cell + ' /Node:' + nodeName + '/Server:' + serverName + '/RASLoggingService:/')
  result = AdminConfig.modify(RASLoggingService, '[[enable false]]')
  highPerformanceExtensibleLogging = AdminConfig.getid('/Cell:' + cell + '/Node:' + nodeName + '/Server:' + serverName + '/HighPerformanceExtensibleLogging:/')
  result = AdminConfig.modify(highPerformanceExtensibleLogging,'[[enable true]]')
  hpelLog = AdminConfig.showAttribute(highPerformanceExtensibleLogging,'hpelLog')
  hpelTextLog = AdminConfig.showAttribute(highPerformanceExtensibleLogging,'hpelTextLog')
  hpelTrace = AdminConfig.showAttribute(highPerformanceExtensibleLogging,'hpelTrace')
  for log in ( hpelLog, hpelTextLog, hpelTrace):
    print ' - configuring ' + log + ':'
    print '   - restart log at 12 AM'
    result = AdminConfig.modify(log, '[[fileSwitchTime 168]]')
    print '   - setting out of space action to purge old records'
    result = AdminConfig.modify(log, '[[outOfSpaceAction PurgeOld]]')
    print '   - disable purge by size'
    result = AdminConfig.modify(log, '[[purgeBySizeEnabled false]]')
    print '   - disable purge by time'
    result = AdminConfig.modify(log, '[[purgeByTimeEnabled false]]')
 
cell = AdminControl.getCell()
nodes = AdminConfig.list('Node').splitlines()
for node in nodes:
  nodeName = AdminConfig.showAttribute(node, 'name')
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + nodeName + ']').splitlines()
  for server in servers:
    configureHpel(server,nodeName)
  dmgrs = AdminTask.listServers('[-serverType DEPLOYMENT_MANAGER -nodeName ' + nodeName + ']').splitlines()
  for dmgr in dmgrs:
    configureHpel(dmgr,nodeName)
  nodeagents = AdminTask.listServers('[-serverType NODE_AGENT -nodeName ' + nodeName + ']').splitlines()
  for nodeagent in nodeagents:
    configureHpel(nodeagent,nodeName)
 
print '+++ saving configuration +++'
result = AdminConfig.save()
 
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
print '--- synchronizing nodes ---'
result = AdminControl.invoke(dmgr, 'syncActiveNodes', '[false]')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/enable_hpel.py"
```

**Server: was855-1, was855-2**

#### Restart cell

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers"
```

**Server: was855-1**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh"
```

**Server: was855-1, was855-2**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startNode.sh" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startServer.sh server1"
```

## Single sign-on configuration

### Enable SAML

ADFS will send email in the mail attribute, and WAS will use the mail as the principal attribute.

**Server: was855-1**

#### Create a server, and cluster to test SAML

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/create_saml_cluster.py"
cell = AdminControl.getCell()

print 'create SamlCluster'
result = AdminTask.createCluster('[-clusterConfig [-clusterName SamlCluster -preferLocal true]]')

isFirstMemberMade = 'false'
managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  if ( isFirstMemberMade != 'true' ):
    print 'create a cluster member SamlServer_' + managedNodeName + ' on each node ' + managedNodeName + ' as first member'
    result = AdminTask.createClusterMember('[-clusterName SamlCluster -memberConfig [-memberNode ' + managedNodeName + ' -memberName SamlServer_' + managedNodeName + ' -memberWeight 2 -genUniquePorts true -replicatorEntry false] -firstMember [-templateName default -nodeGroup DefaultNodeGroup -coreGroup DefaultCoreGroup -resourcesScope cluster]]')
    isFirstMemberMade = 'true'
  else:
    print 'create a cluster member SamlServer_' + managedNodeName + ' on each node ' + managedNodeName
    result = AdminTask.createClusterMember('[-clusterName SamlCluster -memberConfig [-memberNode ' + managedNodeName + ' -memberName SamlServer_' + managedNodeName + ' -memberWeight 2 -genUniquePorts true -replicatorEntry false]]')

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ perform full resynchronizing +++'
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
nodeNames = AdminTask.listNodes().splitlines()
for nodeName in nodeNames:
  nodeCompleteObjectName = AdminControl.completeObjectName('type=NodeSync,node=' + nodeName + ',*')
  if ( nodeCompleteObjectName != '' ):
    nodeAgentCompleteObjectName = AdminControl.completeObjectName('type=ConfigRepository,node=' + nodeName + ',process=nodeagent,*')
    result = AdminControl.invoke(nodeCompleteObjectName, 'sync')
    result = AdminControl.invoke(nodeAgentCompleteObjectName, 'refreshRepositoryEpoch')
    result = AdminControl.invoke(cellCompleteobjectName, 'syncNode', '[' + nodeName + ']')

print 'waiting for 60 seconds'
sleep(60)

managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  applicationServers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for applicationServer in applicationServers:
    applicationServerName = AdminConfig.showAttribute(applicationServer, 'name')
    if applicationServerName == 'SamlServer_' + managedNodeName:
      print 'starting ' + applicationServerName + ' on ' + managedNodeName
      AdminControl.startServer(applicationServerName,managedNodeName)

apps = AdminApp.list().splitlines()
for app in apps:
  if ( app == 'DefaultApplication.ear' ):
    print 'uninstalling previously installed DefaultApplication.ear'
    result =  AdminApp.uninstall('DefaultApplication.ear') 

print 'installing DefaultApplication.ear'
result = AdminApp.install('/opt/IBM/WebSphere/AppServer/installableApps/DefaultApplication.ear')

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
result = AdminControl.invoke(dmgr, 'multiSync', '[false]')

print 'sleeping for 60 seconds'
result = sleep(60)

print 'map DefaultApplication.ear to SamlCluster, and webservers'
mapModulesToServer = 'WebSphere:cell=' + cell + ',cluster=SamlCluster'
unmanagedNodeNames = AdminTask.listUnmanagedNodes().splitlines()
for unmanagedNodeName in unmanagedNodeNames:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + unmanagedNodeName + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    mapModulesToServer = mapModulesToServer + '+WebSphere:cell=' + cell + ',node=' + unmanagedNodeName + ',server=' + webserverName

result = AdminApp.edit('DefaultApplication.ear', '[ -MapModulesToServers [[ "Increment EJB module" Increment.jar,META-INF/ejb-jar.xml ' + mapModulesToServer + ' ][ "Default Web Application" DefaultWebApplication.war,WEB-INF/web.xml ' + mapModulesToServer + ']]]' )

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
      print 'starting DefaultApplication.ear on ' + managedNodeName
      appManager = AdminControl.queryNames('type=ApplicationManager,process=SamlServer_' + managedNodeName + ',*')
      result = AdminControl.invoke(appManager, 'startApplication','DefaultApplication.ear')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wpsadmin_local -password passw0rd -f /tmp/create_saml_cluster.py"
```

**Server: was855-1**

#### Install SAML SP application on PortalCluster

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -username wasadmin -password passw0rd -f /opt/IBM/WebSphere/AppServer/bin/installSamlACS.py install SamlCluster"
```

**Server: was855-1**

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

**Server: was855-1**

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

**Server: was855-1**

#### Create SAML TAI SP configuration

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/enable-saml.py"
print 'adding SAML TAI'
result = AdminTask.addSAMLTAISSO('-enable true -acsUrl https://was855ihs.dmz.example.com:443/samlsps/wps -trustStoreName SAMLKeyStore -keyStoreName SAMLKeyStore -keyAlias samlSP-certificate -keyName samlSP-certificate -keyPassword WebAS -errorPage https://adfs.example.com/adfs/ls/IdpInitiatedSignOn.aspx?loginToRp=https://was855ihs.dmz.example.com:443/samlsps/wps -idMap localRealm') 
print '******* saving configuration *******'
result = AdminConfig.save()
print 'setting additional SAML TAI properties'
result = AdminTask.configureInterceptor('[-interceptor com.ibm.ws.security.web.saml.ACSTrustAssociationInterceptor -customProperties ["sso_1.sp.targetUrl=https://was855ihs.dmz.example.com/wps/myportal","sso_1.sp.principalName=uid","sso_1.sp.acsErrorPage=https://adfs.example.com/adfs/ls/IdpInitiatedSignOn.aspx?loginToRp=https://was855ihs.dmz.example.com:443/samlsps/wps","sso_1.sp.useRealm=ldap.example.com:636","sso_1.sp.login.error.page=https://adfs.example.com/adfs/ls/IdpInitiatedSignOn.aspx?loginToRp=https://was855ihs.dmz.example.com:443/samlsps/wps","sso_1.sp.useRealm=ldap.example.com:636","sso_1.sp.filter=request-url%=/wps/myportal"] ]') 
print '******* saving configuration *******'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -username wasadmin -password passw0rd -f /tmp/enable-saml.py"
```

**Server: was855-1**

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

**Server: was855-1, was855-2**

#### Restart cell

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers"
```

**Server: was855-1**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh"
```

**Server: was855-1, was855-2**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startNode.sh"
```

**Server: was855-1**

#### Retrieve IdP metadata from ADFS server

ADFS sends the XML meta data as one line which makes it easier to delete nodes, and both subnode occurrences of \<RoleDescriptor …\>...\</RoleDescriptor\> using sed. And in the end we format the XML using xmllint, so it's easier to read.

```
curl https://adfs.example.com/FederationMetadata/2007-06/FederationMetadata.xml | sed 's|<RoleDescriptor.*/RoleDescriptor>||g' | xmllint -format - > /tmp/samlidp.xml
```

**Server: was855-1**

#### Add IdP certificate to SAML keystore

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/add_idp.py"
cell = AdminControl.getCell()
result = AdminTask.importSAMLIdpMetadata('-idpMetadataFileName /tmp/samlidp.xml -idpId 1 -ssoId 1 -signingCertAlias "ADFS Signing - adfs.example.com"')
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/add_idp.py"
```

**Server: was855-1, was855-2**

#### Restart cell

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers"
```

**Server: was855-1**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh"
```

**Server: was855-1, was855-2**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startNode.sh" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startServer.sh server1"
```

**Server: was855-1**

#### Export SAML SP metadata to IHS, and import it into ADFS

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/export_samlsp_data.py"
print 'exporting SAML SP meta data into /tmp/spdata.xml'
result = AdminTask.exportSAMLSpMetadata('-spMetadataFileName /tmp/spdata.xml -ssoId 1')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/export_samlsp_data.py"
```

**Server: was855ihs-1, was855ihs-2**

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

**Server: was855-1**

#### Upload the file to IHS from the DMGR

```
curl --noproxy was855ihs-1.dmz.example.com --user ihsadmin:passw0rd --upload-file /tmp/spdata.xml https://was855ihs-1.dmz.example.com:8008/saml/

curl --noproxy was855ihs-2.dmz.example.com --user ihsadmin:passw0rd --upload-file /tmp/spdata.xml https://was855ihs-2.dmz.example.com:8008/saml/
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
-Name 'was855ihs.dmz.example.com' `
-Enabled 1 `
-EncryptClaims 1 `
-AutoUpdateEnabled 1 `
-MonitoringEnabled 1 `
-IssuanceAuthorizationRules $IssuanceAuthorizationRules `
-IssuanceTransformRules $IssuanceTransformRules `
-MetadataURL 'https://was855ihs.dmz.example.com/saml/spdata.xml'
```

That's it.

Technically speaking WAS doesn't currently support SP initiated logins, so you must login to ADFS first, and then from there ADFS sends you back to WAS.

Its because WAS SAML TAI have been instructed to send you to an ADFS URL for signing into the Portal relaying party trust for portal, https://adfs.example.com/adfs/ls/IdpInitiatedSignOn.aspx?loginToRp=https://was855ihs.dmz.example.com:443/samlsps/wps, and you'll be redirected back to WAS afterwards.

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
-TargetName was855ihs.dmz.example.com `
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
-TargetName was855ihs.dmz.example.com `
-IssuanceTransformRules $IssuanceTransformRuleSet.ClaimRulesString
```

### Alternative SAML TAI properties

**Server: was855-1**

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

**Server: was855-1**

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

**Server: was855-1**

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

**Server: was855-1**

#### Removing SAML components

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /opt/IBM/WebSphere/AppServer/bin/installSamlACS.py remove"
```

**Server: was855-1**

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

**Server: was855-1**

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

**Server: was855-1, was855-2**

#### Restart cell

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers"
```

**Server: was855-1**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh"
```

**Server: was855-1, was855-2**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startNode.sh" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startServer.sh server1"
```

**Server: adfs01**

#### Remove relying party trust from ADFS

```
Remove-AdfsRelyingPartyTrust -TargetName was855ihs.dmz.example.com
```

### Enable SPNEGO SSO

You need to create a Service Principal Name for the fully qualified domain name (FQDN) of either a load balancer IP address, or if you have defined DNS canonical names (CNAME) (i.e. DNS alias) for the IHS. For instance your IHS FQDN is ihs855-1.dmz.example.com, and have a DNS CNAME app.example.com. Then you must create both the SPN HTTP/ihs855-1.dmz.example.com, and the SPN HTTP/app.example.com.

So I'll create a couple of a examples of how to create a SPNEGO configuration to the URL https://app.example.com.

**Server: ad01**

#### Example 1. Using a load balancer

Delete the old service account

```
dsrm -noprompt "cn=krb_app,ou=Service Accounts,dc=example,dc=lan"
```

Create the service account again

```
dsadd user "cn=krb_app,ou=Service Accounts,dc=example,dc=lan" -samid krb_app -upn "krb_app@example.lan" -ln krb_app -pwd passw0rd -mustchpwd no -canchpwd no -pwdneverexpires yes -disabled no
```

Add the SPN to the service account

```
setspn -U -S HTTP/app.example.com krb_app
```

**Server: was855-1, was855-2**

Create a directory to store SPNEGO files under

```
if [ ! -d /opt/IBM/WebSphere/spnego]; then mkdir -p /opt/IBM/WebSphere/spnego; fi
```

Delete the old shared keytab if it exist

```
if [ -f /opt/IBM/WebSphere/spnego/krb5.keytab ]; then rm -f /opt/IBM/WebSphere/spnego/krb5.keytab; fi
```

Add a keytab to the shared keytab file with the SPN

```
/opt/IBM/WebSphere/AppServer/java_1.7_64/jre/bin/ktab -k FILE:/opt/IBM/WebSphere/spnego/krb5.keytab -a HTTP/app.example.com@EXAMPLE.LAN passw0rd
```

List the content of the shared keytab

```
/opt/IBM/WebSphere/AppServer/java_1.7_64/jre/bin/ktab -k FILE:/opt/IBM/WebSphere/spnego/krb5.keytab -l
```

Which should give the output

```
KeyTab File Name:  /opt/IBM/WebSphere/spnego/krb5.keytab
KVNO Principal
---- -----------------------------------------
   1 HTTP/app.example.com@EXAMPLE.LAN
```

**Server: ad01**

#### Example 2. Using canonical names

Delete the old service account

```
dsrm -noprompt "cn=krb_ihs8551,ou=Service Accounts,dc=example,dc=lan"
```

Create the service account again

```
dsadd user "cn=krb_ihs8551,ou=Service Accounts,dc=example,dc=lan" -samid krb_ihs8551 -upn "krb_ihs8551@example.lan" -ln krb_ihs8551 -pwd passw0rd -mustchpwd no -canchpwd no -pwdneverexpires yes -disabled no
```

Add the SPN HTTP/ihs855-1.dmz.example.com to the service account

```
setspn -U -S HTTP/ihs855-1.dmz.example.com krb_ihs8551
```

Add the SPN HTTP/app.example.com to the same service account

```
setspn -U -S HTTP/app.example.com krb_ihs8551
```

**Server: was855-1, was855-2**

Create a directory to store SPNEGO files under

```
if [ ! -d /opt/IBM/WebSphere/spnego]; then mkdir -p /opt/IBM/WebSphere/spnego; fi
```

Delete the old shared keytab if it exist

```
if [ -f /opt/IBM/WebSphere/spnego/krb5.keytab ]; then rm -f /opt/IBM/WebSphere/spnego/krb5.keytab; fi
```

Add a keytab to the shared keytab file with the SPN HTTP/ihs855-1.dmz.example.com

```
/opt/IBM/WebSphere/AppServer/java_1.7_64/jre/bin/ktab -k FILE:/opt/IBM/WebSphere/spnego/krb5.keytab -a HTTP/ihs855-1.dmz.example.com@EXAMPLE.LAN passw0rd
```

Add a keytab to the shared keytab file with the SPN HTTP/app.example.com

```
/opt/IBM/WebSphere/AppServer/java_1.7_64/jre/bin/ktab -k FILE:/opt/IBM/WebSphere/spnego/krb5.keytab -a HTTP/app.example.com@EXAMPLE.LAN passw0rd
```

List the content of the shared keytab

```
/opt/IBM/WebSphere/AppServer/java_1.7_64/jre/bin/ktab -k FILE:/opt/IBM/WebSphere/spnego/krb5.keytab -l
```

Which should give the output

```
KeyTab File Name:  /opt/IBM/WebSphere/spnego/krb5.keytab
KVNO Principal
---- -----------------------------------------
   1 HTTP/app.example.com@EXAMPLE.LAN
   1 HTTP/ihs855-1.dmz.example.com@EXAMPLE.LAN
```

From this point the configuration is the same for both examples

**Server: was855-1 was855-2**

#### Create OS kerberos configuration

Prevent other users than members of “was” group, and root to read the keytab.

```
chown root:was /opt/IBM/WebSphere/spnego/krb5.keytab
chmod 0640 /opt/IBM/WebSphere/spnego/krb5.keytab
```

Create global kerberos configuration file:

```
cat > /opt/IBM/WebSphere/spnego/krb5.conf << EOF
[libdefaults]
        default_realm = EXAMPLE.LAN
        default_keytab_name = FILE:/opt/IBM/WebSphere/spnego/krb5.keytab
        default_tkt_enctypes =  rc4-hmac
        default_tgs_enctypes = rc4-hmac
 
[realms]
        EXAMPLE.LAN = {
                kdc = ad01.example.lan:88
                admin_server = ad01.example.lan:749
                default_domain = example.com
        }
 
[domain_realm]
        .example.com = EXAMPLE.LAN
        ad01.example.lan = EXAMPLE.LAN
 
[logging]
        kdc = FILE:/var/krb5/log/krb5kdc.log
        admin_server = FILE:/var/krb5/log/kadmin.log
        default = FILE:/var/krb5/log/krb5lib.log
EOF
```

**Server: ihs855-1 ihs855-2**

#### Create redirection page for clients that doesn’t support SPNEGO

Ref: http://www.ibm.com/support/knowledgecenter/SSYGQH_5.5.0/admin/secure/t_install_kerb_create_redirect-page.html

NB: There HTML page presented in the link above is bad. So I've corrected it below:

```
cat > /opt/IBM/HTTPServer/htdocs/noSpnegoRedirect.html << EOF
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<!--
  Notes:
   - This file should be served from an unprotected website. Alternatively, 
     it can be loaded from the WebSphere Application Server file system.
   - Any imbedded graphics/javascript/css must be loaded from an unprotected 
     website.
   - This file is loaded after WebSphere Application Server is initialized. 
     If changes to this file are necessary, restart WebSphere Application 
     Server.
   - This file is returned whenever the SPNEGO TAI receives an NTLM token 
     for any application in the cell. In other words, this file is generic 
     for all applications. However, by using the document.location 
     Javascript, we can get the original URL, and redirect to that original 
     URL with the "?noSPNEGO" text added - thus forcing the standard 
     application userid/password challenge.
-->
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
  <head>
    <meta http-equiv="Content-Type" content="text/html;charset=utf-8" />
    <title>Switching to form-based login</title>
    <script type="text/javascript">
      var origUrl=""+document.location;
      if (origUrl.indexOf("noSPNEGO")<0) {
          if (origUrl.indexOf('?')>=0) origUrl+="&noSPNEGO";
          else origUrl+="?noSPNEGO";
      }
      function redirTimer() {
          self.setTimeout("self.location.href=origUrl;",0);
      }
    </script>
    <script type="text/javascript">
      var titleNode = document.createElement('title');    
      titleNode.innerHTML = 'Redirect to ';   
      var origUrlText = document.createTextNode(origUrl);   
      titleNode.appendChild(origUrlText); 
      document.getElementsByTagName('head')[0].appendChild(titleNode);
    </script>
  </head>
  <body onload="redirTimer()" />
</html>
EOF
```

**Server: was855-1**

#### Create WAS kerberos configuration

```
cat > /tmp/setupSpnego.py << EOF
print "adding SPNEGO filter"
result = AdminTask.addSpnegoFilter('[-hostName app.example.com -krb5Realm EXAMPLE.LAN -filterCriteria request-url!=noSPNEGO -filterClass com.ibm.ws.security.spnego.HTTPHeaderFilter -spnegoNotSupportedPage http://app.example.com/noSpnegoRedirect.html -ntlmTokenReceivedPage http://app.example.com/noSpnegoRedirect.html -trimUserName true -enabledGssCredDelegate false]')
print "setting SPNEGO global configuration"
result = AdminTask.configureSpnego('[-enabled true -dynamicReload true -allowAppAuthMethodFallback true -krb5Config /opt/IBM/WebSphere/spnego/krb5.conf -krb5Keytab /opt/IBM/WebSphere/spnego/krb_app.keytab]')
print "setting SPN not to use canonical host"
result = AdminTask.setAdminActiveSecuritySettings('[-customProperties ["com.ibm.websphere.security.krb.canonical_host=false"]]')
print "***** saving configuration *****"
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/setupSpnego.py"
```

**Server: was855-1, was855-2**

#### Restart cell

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/stopNode.sh -username wasadmin -password passw0rd -stopservers"
```

**Server: was855-1**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/stopManager.sh -username wasadmin -password passw0rd" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/startManager.sh"
```

**Server: was855-1, was855-2**

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startNode.sh" && \
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/startServer.sh server1"
```

**Server: Domain workstation**

You of course have to make sure that the domain group policies have added \*.example.com, and \*.dmz.example.com to the Local Intranet security zone, and that IE have Integrated Windows Authentication enabled. But if so, then you should be able to open IE, and open http://app.example.com, and log in automatically

## Create web front-end load balancer

### Installing, and configuring IBM WebSphere Edge Component 8.5.5.1

**Server: edge85-1 edge85-2**

#### Installing IBM Edge IPv4/IPv6 Load Balancer (ULB) 8.5.5.1

You cannot update Edge component 8.5.5.0 to 8.5.5.2. The base installation must be 8.5.0.0. So you have to download Edge ULB 8.5.0.0, and extract it first. You can discard the 8.5.5.0 repository, because you wont need it anyway.

```
imcl install com.ibm.websphere.EDGELBIPV4IPV6.v85,'Load Balancer',Dipatcher,'Metric Server','Content Based Routing','Site Selector'\
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/Edge/ULB\
 -installationDirectory /opt/IBM/WebSphere/Edge/ULB\
 -log /tmp/install-edgeulb8551-log.xml\
 -nl en\
 -record /tmp/install-edgeulb8551-response.xml\
 -repositories /net/files/srv/install/edge/8500/lb/ipv6/disk1,\
/net/files/srv/install/wasfps/8551/edge/lb/ipv6\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -showVerboseProgress
```

**Server: edge85-1 edge85-2**

#### Configuring IBM Edge IPv4/IPv6 Load Balancer (ULB) 8.5.5.1

```
cp /opt/IBM/WebSphere/Edge/ULB/servers/configurations/dispatcher/default.cfg /opt/IBM/WebSphere/Edge/ULB/servers/configurations/dispatcher/default.cfg.original

cat >> /opt/IBM/WebSphere/Edge/ULB/servers/configurations/dispatcher/default.cfg << EOT
dscontrol set loglevel 1
dscontrol set logsize 10485760

dscontrol executor start
dscontrol executor set nfa ${HOSTNAME}.example.com
dscontrol executor nicconfig auto

dscontrol cluster add was85.example.com
dscontrol cluster set was85.example.com proportions 49 50 1 0

dscontrol port add was85.example.com@80 selectionalgorithm connection
dscontrol port set was85.example.com@80 staletimeout 6400
dscontrol port set was85.example.com@80 weightbound 20

dscontrol server add was85.example.com@80@ihs855-1.dmz.example.com
dscontrol server set was85.example.com@80@ihs855-1.dmz.example.com weight 5
dscontrol server add was85.example.com@80@ihs855-2.dmz.example.com
dscontrol server set was85.example.com@80@ihs855-2.dmz.example.com weight 14

dscontrol port add was85.example.com@443 selectionalgorithm connection
dscontrol port set was85.example.com@443 staletimeout 6400
dscontrol port set was85.example.com@443 weightbound 20

dscontrol server add was85.example.com@443@ihs855-1.dmz.example.com
dscontrol server set was85.example.com@443@ihs855-1.dmz.example.com weight 5
dscontrol server add was85.example.com@443@ihs855-2.dmz.example.com
dscontrol server set was85.example.com@443@ihs855-2.dmz.example.com weight 14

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
/opt/IBM/WebSphere/Edge/ULB/bin/dscontrol server report was85.example.com@80@
/opt/IBM/WebSphere/Edge/ULB/bin/dscontrol server report was85.example.com@443@
```

**Server: ihs855-1 ihs855-2**

#### Add Edge cluster IP to webservers loopback device

```
ip -4 addr add $(host was85.example.com | sed 's/^.*has address //g')/32 dev lo
```

## Creating SysV start-stop scripts

### WebSphere Application Servers

**Server: was855-1**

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

**Server: was855-2**

```
/opt/IBM/WebSphere/AppServer/bin/wasservice.sh \
-add ${HOSTNAME}-B-Node01-nodeagent \
-serverName nodeagent \
-profilePath /opt/IBM/WebSphere/AppServer/profiles/AppSrv01 \
-userid was \
-wasHome /opt/IBM/WebSphere/AppServer \
-stopArgs "-username wasadmin -password passw0rd"

/opt/IBM/WebSphere/AppServer/bin/wasservice.sh \
-add ${HOSTNAME}-C-Node01-server1 \
-serverName server1 \
-profilePath /opt/IBM/WebSphere/AppServer/profiles/AppSrv01 \
-userid was \
-wasHome /opt/IBM/WebSphere/AppServer \
-stopArgs "-username wasadmin -password passw0rd"
```

If you DON’T want the WAS servers to start at boot then run:

```
chkconfig ${HOSTNAME}-C-Node01-server1_was.init off
chkconfig ${HOSTNAME}-B-Node01-nodeagent_was.init off
```

**Server: was855-1 was855-2**

The su command in the WAS SysV scripts is broken, so here's how to fix it.

```
sed -i 's|su -c "\\"${startCmd}\\" \\"${SERVERNAME}\\" ${STARTARGS} $@" ${RUNASUSER}|su - ${RUNASUSER} -s /bin/sh -c "\\"${startCmd}\\" \\"${SERVERNAME}\\" ${STARTARGS} $@"|' /etc/init.d/*_was.init
sed -i 's|su -c "\\"${stopCmd}\\" \\"${SERVERNAME}\\" ${STOPARGS} $@" ${RUNASUSER}|su - ${RUNASUSER} -s /bin/sh -c "\\"${stopCmd}\\" \\"${SERVERNAME}\\" ${STOPARGS} $@"|' /etc/init.d/*_was.init
```

### IBM HTTP Servers

**Server: ihs855-1 ihs855-2**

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

**Server: ihs855-1 ihs855-2**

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

ULB_HOST="was85.example.com"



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

## Create Application Server Test Cluster

This is a test to check that WAS is able to

- Create WAS Cluster
- Create WAS servers
- Install EAR application
- Map Applications to cluster, and IHS servers
- Check that session failover works between cluster servers
- Delete application
- Delete Cluster
- Delete servers

**Server: was855-1**

#### Start off by cleaning environment

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/was-verfication-test-cleanup.py"
cell = AdminControl.getCell()

managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  applicationServers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for applicationServer in applicationServers:
    applicationServerName = AdminConfig.showAttribute(applicationServer, 'name')
    if applicationServerName == 'testserver_' + managedNodeName:
      print 'stopping DefaultApplication.ear on ' + managedNodeName
      appManager = AdminControl.queryNames('type=ApplicationManager,process=testserver_' + managedNodeName + ',*')
      result = AdminControl.invoke(appManager, 'stopApplication','DefaultApplication.ear')

apps = AdminApp.list().splitlines()
for app in apps:
  if ( app == 'DefaultApplication.ear' ):
    print 'uninstalling DefaultApplication.ear'
    result =  AdminApp.uninstall('DefaultApplication.ear') 

print '******* saving configuration *******'
result = AdminConfig.save()

managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  applicationServers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for applicationServer in applicationServers:
    applicationServerName = AdminConfig.showAttribute(applicationServer, 'name')
    if applicationServerName == 'testserver_' + managedNodeName:
      print 'stopping ' + applicationServerName + ' on ' + managedNodeName
      result = AdminControl.stopServer(applicationServerName,managedNodeName)
      print 'deleting ' + applicationServerName + ' on ' + managedNodeName
      result = AdminTask.deleteServer('[-serverName ' + applicationServerName + ' -nodeName ' + managedNodeName + ' ]')
        
print '******* saving configuration *******'
result = AdminConfig.save()

clusters = AdminConfig.list('ServerCluster').splitlines()
for cluster in clusters:
  clusterName = AdminConfig.showAttribute(cluster,'name')
  if ( clusterName == 'TestCluster' ):
    print 'deleting TestCluster'
    result = AdminTask.deleteCluster('[-clusterName TestCluster ]') 

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ perform full resynchronizing +++'
cell = AdminControl.getCell()
cellCompleteobjectName = AdminControl.completeObjectName('type=CellSync,cell=' + cell + ',*')
nodeNames = AdminTask.listNodes().splitlines()
for nodeName in nodeNames:
  nodeCompleteObjectName = AdminControl.completeObjectName('type=NodeSync,node=' + nodeName + ',*')
  if ( nodeCompleteObjectName != '' ):
    nodeAgentCompleteObjectName = AdminControl.completeObjectName('type=ConfigRepository,node=' + nodeName + ',process=nodeagent,*')
    result = AdminControl.invoke(nodeCompleteObjectName, 'sync')
    result = AdminControl.invoke(nodeAgentCompleteObjectName, 'refreshRepositoryEpoch')
    result = AdminControl.invoke(cellCompleteobjectName, 'syncNode', '[' + nodeName + ']')

print ''
print '>>>>>>>>> The test cluster, servers etc have now been removed'
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/was-verfication-test-cleanup.py"
```

**Server: was855-1**

#### Setup the testing components

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/was-verfication-test-setup.py"
import os

cell = AdminControl.getCell()

print 'create TestCluster'
result = AdminTask.createCluster('[-clusterConfig [-clusterName TestCluster -preferLocal true]]')

isFirstMemberMade = 'false'
managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  if ( isFirstMemberMade != 'true' ):
    print 'create a cluster member testserver_' + managedNodeName + ' on each node ' + managedNodeName + ' as first member'
    result = AdminTask.createClusterMember('[-clusterName TestCluster -memberConfig [-memberNode ' + managedNodeName + ' -memberName testserver_' + managedNodeName + ' -memberWeight 2 -genUniquePorts true -replicatorEntry false] -firstMember [-templateName default -nodeGroup DefaultNodeGroup -coreGroup DefaultCoreGroup -resourcesScope cluster]]')
    isFirstMemberMade = 'true'
  else:
    print 'create a cluster member testserver_' + managedNodeName + ' on each node ' + managedNodeName
    result = AdminTask.createClusterMember('[-clusterName TestCluster -memberConfig [-memberNode ' + managedNodeName + ' -memberName testserver_' + managedNodeName + ' -memberWeight 2 -genUniquePorts true -replicatorEntry false]]')

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node


managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  applicationServers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for applicationServer in applicationServers:
    applicationServerName = AdminConfig.showAttribute(applicationServer, 'name')
    if applicationServerName == 'testserver_' + managedNodeName:
      print 'starting ' + applicationServerName + ' on ' + managedNodeName
      AdminControl.startServer(applicationServerName,managedNodeName)

print 'installing DefaultApplication.ear'
result = AdminApp.install(os.environ['WAS_HOME'] + '/installableApps/DefaultApplication.ear')

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node

print 'map DefaultApplication.ear to TestCluster, and webservers'
mapModulesToServer = 'WebSphere:cell=' + cell + ',cluster=TestCluster'
unmanagedNodeNames = AdminTask.listUnmanagedNodes().splitlines()
for unmanagedNodeName in unmanagedNodeNames:
  webservers = AdminTask.listServers('[-serverType WEB_SERVER -nodeName ' + unmanagedNodeName + ']').splitlines()
  for webserver in webservers:
    webserverName = AdminConfig.showAttribute(webserver, 'name')
    mapModulesToServer = mapModulesToServer + '+WebSphere:cell=' + cell + ',node=' + unmanagedNodeName + ',server=' + webserverName

result = AdminApp.edit('DefaultApplication.ear', '[ -MapModulesToServers [[ "Increment EJB module" Increment.jar,META-INF/ejb-jar.xml ' + mapModulesToServer + ' ][ "Default Web Application" DefaultWebApplication.war,WEB-INF/web.xml ' + mapModulesToServer + ']]]' )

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
    print 'Stopping ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(webserverCON, 'stop', '[' + cell + ' ' + nodeName + ' ' + webserverName + ']')
    print 'Starting ' + webserverName + ' on ' + nodeName
    result = AdminControl.invoke(webserverCON, 'start', '[' + cell + ' ' + nodeName + ' ' + webserverName + ']')

managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  applicationServers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for applicationServer in applicationServers:
    applicationServerName = AdminConfig.showAttribute(applicationServer, 'name')
    if applicationServerName == 'testserver_' + managedNodeName:
      print 'starting DefaultApplication.ear on ' + managedNodeName
      appManager = AdminControl.queryNames('type=ApplicationManager,process=testserver_' + managedNodeName + ',*')
      result = AdminControl.invoke(appManager, 'startApplication','DefaultApplication.ear')

print ''
print '>>>>>>>>> The cluster is now started with all servers - SE LETS TEST!'
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/was-verfication-test-setup.py"
```

**Server: was855-1**

#### Test failover

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/was-verfication-test-testing.py"
import sys

cell = AdminControl.getCell()

print 'check that you can login to the following URLs:'
unmanagedNodeNames = AdminTask.listUnmanagedNodes().splitlines()
for unmanagedNodeName in unmanagedNodeNames:
  unmanagedNode = AdminConfig.getid('/Cell:' + cell + '/Node:' + unmanagedNodeName + ' ')
  unmanagedNodeNameHostName = AdminConfig.showAttribute(unmanagedNode, 'hostName')
  print ' https://' + unmanagedNodeNameHostName + '/snoop'

print 'after checking that snoop works, then *DO NOT* close your browser.'
print 'press [ENTER] when you are done'
result = sys.stdin.readline()

print 'testing session failover'
managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  applicationServers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for applicationServer in applicationServers:
    applicationServerName = AdminConfig.showAttribute(applicationServer, 'name')
    if applicationServerName == 'testserver_' + managedNodeName:
      print 'stopping ' + applicationServerName + ' on ' + managedNodeName
      result = AdminControl.stopServer(applicationServerName,managedNodeName)
      print ''
      print '>>>>>>>>>> check that snoop is still working on the webserver(s) listed above, and that you are not asked to login again'
      print 'press [ENTER] when you are done'
      result = sys.stdin.readline()
      print 'starting ' + applicationServerName + ' on ' + managedNodeName
      result = AdminControl.startServer(applicationServerName,managedNodeName)

print ''
print '>>>>>>>>> So if you did not lose you snoop session while starting, and stopping the servers, then that means that WAS is working as expected'
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/was-verfication-test-testing.py"
```

**Server: was855-1**

#### Mommy always told me to clean up after myself

```
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/was-verfication-test-cleanup.py"
```

## Other miscellaneous tasks

### Create JBDC Data Source

**Server: was855-1**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/createDS.py"
import re

databaseHostOne='db2-1.example.com'
databasePortOne='50001'
databaseName='appdata'
databaseUsername='db2run1'
databasePassword='passw0rd'
databaseDriverPath='/opt/ibm/db2/V10.5/java'
applicationServerCluster='serverCluster'
newDatasourceName=databaseName + 'dbDS'
newJDBCProviderName=databaseName + 'dbJDBC_db2'
newDatasourceJAAS=databaseName + 'dbDSJAASAuth'

# If using client rerouting, then set databaseHadr to true, databaseHostTwo
# to 2nd DB host, and databasePortTwo to 2nd DB port.
databaseHadr='false'
databaseHostTwo=''
databasePortTwo=''

def modifyJ2eeResourceProperty(propertySet, name, value):
  j2eeResourceProperty = AdminConfig.list('J2EEResourceProperty', propertySet)
  if len(j2eeResourceProperty) > 0:
    j2eeResourceProperty = j2eeResourceProperty.splitlines()
    for property in j2eeResourceProperty:
      found = 0
      n = AdminConfig.showAttribute(property, 'name')
      if n == name:
        result = AdminConfig.modify(property, [['value', value]])
        found = 1
        return
    if found == 0:
      result = AdminConfig.create('J2EEResourceProperty', propertySet, [['name', name], ['type', 'java.lang.String'], ['description', ''], ['value', value], ['required', 'false']])

def configureDataSourceClientReroute(dataSourceName, hosts, ports, retryInterval, retryCount):
  print 'Configuring Client Rerouting for DataSource: ' + dataSourceName
  dataSourceId = AdminConfig.getid(dataSourceName)
  if len(dataSourceId) < 1: return
  propertySet = AdminConfig.showAttribute(dataSourceId, 'propertySet')
  modifyJ2eeResourceProperty(propertySet, 'clientRerouteAlternateServerName', hosts)
  modifyJ2eeResourceProperty(propertySet, 'clientRerouteAlternatePortNumber', ports)
  modifyJ2eeResourceProperty(propertySet, 'retryIntervalForClientReroute', retryInterval)
  modifyJ2eeResourceProperty(propertySet, 'maxRetriesForClientReroute', retryCount)

def configureDataSourceConnectionPool(dataSourceName, minConnections, maxConnections, agedTimeout):
  print 'Configuring Connection Pool for DataSource: ' + dataSourceName
  dataSourceId = AdminConfig.getid(dataSourceName)
  if len(dataSourceId) < 1: return
  connectionPool = AdminConfig.list('ConnectionPool', dataSourceId)
  attributes = [['minConnections', minConnections], ['maxConnections', maxConnections], ['agedTimeout', agedTimeout]]
  result = AdminConfig.modify(connectionPool, attributes)

def configureDataSourceStatementCacheSize(dataSourceName, statementCacheSize):
  print 'Configuring statement cache size for DataSource: ' + dataSourceName
  dataSourceId = AdminConfig.getid(dataSourceName)
  if len(dataSourceId) < 1: return
  attributes = [['statementCacheSize', statementCacheSize]]
  AdminConfig.modify(dataSourceId, attributes)

dataSources = AdminConfig.list('DataSource').splitlines()
for dataSource in dataSources:
  dataSourceName = AdminConfig.showAttribute(dataSource, 'name')
  if dataSourceName == newDatasourceName:
    print 'removing existing DataSources: ' + dataSourceName
    result = AdminConfig.remove(dataSource)

jDBCProviders = AdminConfig.list('JDBCProvider').splitlines()
for jDBCProvider in jDBCProviders:
  jDBCProviderName = AdminConfig.showAttribute(jDBCProvider, 'name')
  if jDBCProviderName == newJDBCProviderName:
    print 'removing existing JDBC provider: ' + jDBCProviderName
    result = AdminConfig.remove(jDBCProvider)

authDataEntries = AdminTask.listAuthDataEntries().splitlines()
for authDataEntry in authDataEntries:
  authDataEntryList = authDataEntry.split('] [')
  authDataEntryAlias = re.sub('\[\[alias ','', authDataEntryList[0])
  if authDataEntryAlias == newDatasourceJAAS:
    print 'deleting existing conflicting JAAS entries: ' + authDataEntryAlias
    result = AdminTask.deleteAuthDataEntry('[-alias ' + newDatasourceJAAS + ' ]') 

print 'saving configuration'
result = AdminConfig.save()
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
print 'synchronizing nodes'
result = AdminControl.invoke(dmgr, 'syncActiveNodes', '[false]')

variableSubstitutionEntries = AdminConfig.list('VariableSubstitutionEntry').splitlines()
for variableSubstitutionEntry in variableSubstitutionEntries:
  variableSubstitutionEntrySymbolicName = AdminConfig.showAttribute(variableSubstitutionEntry, 'symbolicName')
  if (variableSubstitutionEntrySymbolicName == 'DB2_JCC_DRIVER_PATH'):
    print 'found WAS variable DB2_JCC_DRIVER_PATH - setting value to ' + databaseDriverPath
    result = AdminConfig.modify(variableSubstitutionEntry, '[[value \"' + databaseDriverPath + '\"]]')
  if (variableSubstitutionEntrySymbolicName == 'UNIVERSAL_JDBC_DRIVER_PATH'):
    print 'found WAS variable UNIVERSAL_JDBC_DRIVER_PATH - setting value to ' + databaseDriverPath
    result = AdminConfig.modify(variableSubstitutionEntry, '[[value \"' + databaseDriverPath + '\"]]')
  if (variableSubstitutionEntrySymbolicName == 'DB2_JCC_DRIVER_NATIVEPATH'):
    print 'found WAS variable DB2_JCC_DRIVER_NATIVEPATH - setting value to ' + databaseDriverPath
    result = AdminConfig.modify(variableSubstitutionEntry, '[[value \"' + databaseDriverPath + '\"]]')

print 'creating JAAS entries'
result = AdminTask.setAdminActiveSecuritySettings('[-customProperties[\"com.ibm.websphere.security.JAASAuthData.removeNodeNameGlobal=true\"]]')
result = AdminConfig.save()
result = AdminTask.createAuthDataEntry('[-alias ' + newDatasourceJAAS + ' -user ' + databaseUsername + ' -password ' + databasePassword + ' -description \"JAAS Alias for DataSource ' + newDatasourceName + '\" ]')
result = AdminTask.setAdminActiveSecuritySettings('[-customProperties[\"com.ibm.websphere.security.JAASAuthData.removeNodeNameGlobal=\"]]')
result = AdminConfig.save()

print 'creating JDBCProvider'
JDBCProvider = AdminTask.createJDBCProvider('[-scope Cluster=' + applicationServerCluster + ' -databaseType DB2 -providerType \"DB2 Universal JDBC Driver Provider\" -implementationType \"XA data source\" -name ' + newJDBCProviderName + ' -description \"\" -classpath [${DB2_JCC_DRIVER_PATH}/db2jcc4.jar ${UNIVERSAL_JDBC_DRIVER_PATH}/db2jcc_license_cu.jar ${DB2_JCC_DRIVER_PATH}/db2jcc_license_cisuz.jar ${PUREQUERY_PATH}/pdq.jar ${PUREQUERY_PATH}/pdqmgmt.jar ] -nativePath [${DB2UNIVERSAL_JDBC_DRIVER_NATIVEPATH} ]]')
result = AdminConfig.save()

print 'creating DataSources'
Datasource = AdminTask.createDatasource(JDBCProvider, '[-name ' + newDatasourceName + ' -jndiName jdbc/' + newDatasourceName + ' -dataStoreHelperClassName com.ibm.websphere.rsadapter.DB2UniversalDataStoreHelper -containerManagedPersistence false -componentManagedAuthenticationAlias ' + newDatasourceJAAS + ' -xaRecoveryAuthAlias ' + newDatasourceJAAS + ' -configureResourceProperties [[databaseName java.lang.String ' + databaseName + '] [driverType java.lang.Integer 4] [serverName java.lang.String ' + databaseHostOne + '] [portNumber java.lang.Integer ' + databasePortOne + ']]]')
result = AdminConfig.create('MappingModule', Datasource, '[[authDataAlias \"\"] [mappingConfigAlias DefaultPrincipalMapping]]')
result = AdminConfig.save()
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
print 'synchronizing nodes'
result = AdminControl.invoke(dmgr, 'syncActiveNodes', '[false]')

configureDataSourceConnectionPool('/ServerCluster/' + applicationServerCluster + '/JDBCProvider/' + newJDBCProviderName + '/DataSource/' + newDatasourceName + '/', 1, 100, 30)
configureDataSourceStatementCacheSize('/ServerCluster/' + applicationServerCluster + '/JDBCProvider/' + newJDBCProviderName + '/DataSource/' + newDatasourceName + '/', 50)
if ( databaseHadr == 'true' ):
  configureDataSourceClientReroute('/ServerCluster/' + applicationServerCluster + '/JDBCProvider/' + newJDBCProviderName + '/DataSource/' + newDatasourceName + '/', databaseHostOne + ',' + databaseHostTwo, databasePortOne + ',' + databasePortTwo, 30, 3 )

print '+++ saving configuration +++'
result = AdminConfig.save()
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
print 'synchronizing nodes'
result = AdminControl.invoke(dmgr, 'syncActiveNodes', '[false]')
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/createDS.py"
```

### Manage MIME types

**Server: was855-1**

```
cat > /tmp/manageMimeTypes.py << EOF
def listMimeTypes(type='all'):
  virtualHostId = AdminConfig.getid('/VirtualHost:default_host')
  mimeEntries = AdminConfig.list('MimeEntry',virtualHostId)
  for mimeEntry in mimeEntries.splitlines():
    mimeEntryType = AdminConfig.showAttribute(mimeEntry,'type')
    if type == 'all':
      print 'type:       ' + mimeEntryType
      print 'extensions: ' + AdminConfig.showAttribute(mimeEntry,'extensions')
      print '------------------------------------------------------------------------------'
    elif type == mimeEntryType:
      print 'type:       ' + mimeEntryType
      print 'extensions: ' + AdminConfig.showAttribute(mimeEntry,'extensions')

def setMimeEntry(type, extensions):
  print('adding MIME Type: ' + type)
  virtualHostId = AdminConfig.getid('/VirtualHost:default_host')
  mimeEntries = AdminConfig.list('MimeEntry',virtualHostId)
  for mimeEntry in mimeEntries.splitlines():
    mimeEntryType = AdminConfig.showAttribute(mimeEntry, 'type')
    if mimeEntryType == type:
      result = AdminConfig.modify(mimeEntry, [['extensions', extensions]])
      return
  result = AdminConfig.create('MimeEntry', virtualHostId, [['type', type], ['extensions', extensions]])

# List all MIME types
#listMimeTypes()

# List a specific MIME type
#listMimeTypes('video/x-motion-jpeg')

# Add/update MIME Type (multiple extensions are separate with ";" - for instance 'jpeg;jpg')
#setMimeEntry('application/x-font-ttf','ttf')

result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/manageMimeTypes.py"
```

## Troubleshooting

### Working with dumps

Dumps are the best way to discover problems with applications on WAS, and generating dump can be done from wsadmin easily. The script below creates a HEAP, system, and java core dump for either every application server JVM, or just a specific JVM

**Server: was855-1**

Generating HEAP, javacore, or system dumps

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/generate-dumps.py"
def generateDumps(managedNodeName, serverName):
  jvmMBean = AdminControl.queryNames('WebSphere:type=JVM,node=' + managedNodeName + ',process=' + serverName + ',*')
  if jvmMBean != '':
    print '*** generating HEAP dump for ' + managedNodeName + '/' + serverName + ':'
    print AdminControl.invoke(jvmMBean, 'generateHeapDump')
    print '*** generating system dump for ' + managedNodeName + '/' + serverName + ':'
    print AdminControl.invoke(jvmMBean, 'generateSystemDump')
    print '*** generating java core dump for ' + managedNodeName + '/' + serverName + ':'
    print '<no output file is shown by command, but its same location as above>'
    print AdminControl.invoke(jvmMBean, 'dumpThreads')

managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  print 'iterating through all servers in node ' + managedNodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    generateDumps(managedNodeName, serverName)

generateDumps("was855-1CellManager01", "dmgr")
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -username wasadmin -password passw0rd -f /tmp/generate-dumps.py"
```

#### Analyzing dumps

**HEAP dumps**

Chandan Kumar have a fairly good walkthrough of programs to help analyze HEAP dumps on his [blog](https://geekflare.com/websphere-analyze-heap-dump/)

**System dumps**

Although Chandan doesn't mention it, [Eclipse Memory Analyzer (MAT)](http://www.eclipse.org/mat/) with the [IBM Diagnostic Tool Framework for Java](http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/dtfj/) can also read system dumps.

**Javacore dumps**

Personally I just use the IBM Thread and Monitor Dump Analyzer from IBM Support Assistant (or you can download it [here](https://www.ibm.com/developerworks/community/groups/service/html/communityview?communityUuid=2245aa39-fa5c-4475-b891-14c205f7333c) directly) to review javacore dumps, but there's a more comprehensive walkthrough in IBM technote [Problem determination for javacore files from WebSphere Application Server](http://www-01.ibm.com/support/docview.wss?uid=swg21181068)

### Installing Eclipse Memory Analyzer (MAT) with IBM Diagnostic Tool Framework for Java

**Server: workstation**

Installing Eclipse Memory Analyzer (MAT)

```
wget "http://www.eclipse.org/downloads/download.php?file=/mat/1.7/rcp/MemoryAnalyzer-1.7.0.20170613-linux.gtk.x86_64.zip&mirror_id=1" -O /tmp/MemoryAnalyzer-1.7.0.20170613-linux.gtk.x86_64.zip
unzip -d /opt /tmp/MemoryAnalyzer-1.7.0.20170613-linux.gtk.x86_64.zip
```

**Server: workstation**

Installing IBM Diagnostic Tool Framework for Java plugins

```
/opt/mat/MemoryAnalyzer -debug -console -nosplash -application org.eclipse.equinox.p2.director -repository http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/dtfj/ -destination /opt/mat -installIU com.ibm.dtfj.feature.feature.group -consoleLog
```

**Server: workstation**

Installing IBM Extensions for Memory Analyzer plugins

```
/opt/mat/MemoryAnalyzer -debug -console -nosplash -application org.eclipse.equinox.p2.director -repository http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/iema/ -destination /opt/mat -installIU com.ibm.java.diagnostics.memory.analyzer.ctg.feature.feature.group -consoleLog
/opt/mat/MemoryAnalyzer -debug -console -nosplash -application org.eclipse.equinox.p2.director -repository http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/iema/ -destination /opt/mat -installIU com.ibm.java.diagnostics.memory.analyzer.cognosbi.feature.feature.group -consoleLog
/opt/mat/MemoryAnalyzer -debug -console -nosplash -application org.eclipse.equinox.p2.director -repository http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/iema/ -destination /opt/mat -installIU com.ibm.java.diagnostics.memory.analyzer.jse.feature.feature.group -consoleLog
/opt/mat/MemoryAnalyzer -debug -console -nosplash -application org.eclipse.equinox.p2.director -repository http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/iema/ -destination /opt/mat -installIU com.ibm.java.diagnostics.memory.analyzer.util.feature.feature.group -consoleLog
/opt/mat/MemoryAnalyzer -debug -console -nosplash -application org.eclipse.equinox.p2.director -repository http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/iema/ -destination /opt/mat -installIU com.ibm.java.diagnostics.memory.analyzer.was.feature.feature.group -consoleLog
/opt/mat/MemoryAnalyzer -debug -console -nosplash -application org.eclipse.equinox.p2.director -repository http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/iema/ -destination /opt/mat -installIU com.ibm.java.diagnostics.memory.analyzer.wesb.feature.feature.group -consoleLog
/opt/mat/MemoryAnalyzer -debug -console -nosplash -application org.eclipse.equinox.p2.director -repository http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/iema/ -destination /opt/mat -installIU com.ibm.java.diagnostics.memory.analyzer.wps.feature.feature.group -consoleLog
```

**Server: workstation**

Increase the maximum HEAP size for MAT

```
sed -i 's/-Xmx.*/-Xmx4096m/' /opt/mat/MemoryAnalyzer.ini
```

### IBM Health Center

Health Center is - among other things - a profiling tools, which is quite useful for giving more insight into how the application server behaves. There's some links to how to use it.

- [Method Profiling with Health Center](https://www.youtube.com/watch?v=qLo38nv7zAc)
- [IBM Monitoring and Diagnostic Tools for Java - Getting started with Health Center](https://www.ibm.com/developerworks/java/jdk/tools/healthcenter/getting_started.html)
- [Installing Health Center](http://www.ibm.com/support/knowledgecenter/en/SS3KLZ/com.ibm.java.diagnostics.healthcenter.doc/topics/installingagent.html)

**Server: was855-1**

First set environment values with credentials etc

```
export HISTCONTROL=ignoreboth
HEALTHCENTER_USERNAME='healthcenter'
 HEALTHCENTER_PASSWORD='passw0rd'
HEALTHCENTER_PRIVILEGE='readwrite'
 HEALTHCENTER_KEYSTORE_PASSWORD='passw0rd'
```

**Server: was855-1**

Load DMGR start variables into shell environment

```
. /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/setupCmdLine.sh
```

**Server: was855-1**

Create authentication, authorization, and SSL keystores for Health Center

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/create-healthcenter-files.py"
# define credentials, and priviledge
healthcenterUsername = '${HEALTHCENTER_USERNAME}'
healthcenterPassword = '${HEALTHCENTER_PASSWORD}'
healthcenterPrivilege = '${HEALTHCENTER_PRIVILEGE}'

import os

cell = AdminControl.getCell()
healthcenterDirectory = os.environ['CONFIG_ROOT'] + '/cells/' + cell + '/healthcenter/'

if not os.path.exists(healthcenterDirectory):
  print 'creating healthcenter configuration directory, ' + healthcenterDirectory
  os.makedirs(healthcenterDirectory)

print 'creating ' + healthcenterDirectory + 'authentication.txt'
authenticationFile = open(healthcenterDirectory + 'authentication.txt','w')
authenticationFile.write(healthcenterUsername + ' ' + healthcenterPassword + '\n')
authenticationFile.flush()
authenticationFile.close()

print 'creating ' + healthcenterDirectory + 'authorization.txt'
authorizationFile = open(healthcenterDirectory + 'authorization.txt','w')
authorizationFile.write(healthcenterUsername + ' ' + healthcenterPrivilege + '\n')
authorizationFile.flush()
authorizationFile.close()

print 'creating ' + os.environ['CONFIG_ROOT'] + '/cells/' + cell + '/healthcenter.jks'
result = AdminTask.createKeyStore('[-keyStoreName HealthCenterKeystore -scopeName (cell):' + cell + ' -keyStoreDescription "Key store for Health Center certificates" -keyStoreLocation \${CONFIG_ROOT}/cells/' + cell + '/healthcenter.jks -keyStorePassword WebAS -keyStorePasswordVerify WebAS -keyStoreType JKS    -keyStoreInitAtStartup false -keyStoreReadOnly false -keyStoreStashFile false -keyStoreUsage SSLKeys ]')
print '******* saving configuration *******'
result = AdminConfig.save()

print 'creating self-signed certificate in ' + os.environ['CONFIG_ROOT'] + '/cells/' + cell + '/healthcenter.jks'
result = AdminTask.createSelfSignedCertificate('[-signatureAlgorithm SHA256withRSA -keyStoreName HealthCenterKeystore -keyStoreScope (cell):' + cell + ' -certificateAlias HealthCenterCertificate -certificateVersion -certificateSize 2048 -certificateCommonName HealthCenterCertificate -certificateValidDays 365 ]')
print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node

print 'extracting public certificates from HealthCenterKeystore'
result = AdminTask.extractSignerCertificate('[-keyStoreName HealthCenterKeystore -keyStoreScope (cell):' + cell + ' -certificateFilePath /tmp/root.cer -base64Encoded true -certificateAlias root ]') 
result = AdminTask.extractCertificate('[-certificateFilePath /tmp/healthcenter.cer -base64Encoded true -certificateAlias HealthCenterCertificate -keyStoreName HealthCenterKeystore -keyStoreScope (cell):' + cell + ' ]') 
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -username wasadmin -password passw0rd -f /tmp/create-healthcenter-files.py"
```

**Server: was855-1**

Enable Health Center on all application servers

```
cat > /tmp/enable-healthcenter.py << EOF
import re

cell = AdminControl.getCell()

def setJvmGenericArguements(nodeName, serverName, newArgument):
  existingJVMProperties = AdminTask.showJVMProperties('[-nodeName ' + nodeName + ' -serverName ' + serverName + ' -propertyName genericJvmArguments]')
  match = re.search(newArgument, existingJVMProperties)
  if not match:
    print nodeName + '/' + serverName + ' JVM arguement "' + newArgument + '" not found - adding'
    newJVMProperties = existingJVMProperties + ' ' + newArgument
    result = AdminTask.setJVMProperties('[-nodeName ' + nodeName + ' -serverName ' + serverName + ' -genericJvmArguments "' + newJVMProperties + '"]')
  else:
    print nodeName + '/' + serverName + ' JVM on arguement "' + newArgument + '" is already present - skipping'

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
    setJvmGenericArguements(nodeName, serverName, '-Xhealthcenter')
    setJvmCustomProperties(server, [[['name', 'com.ibm.java.diagnostics.healthcenter.agent.port'], ['value', '1972']]])
    setJvmCustomProperties(server, [[['name', 'com.ibm.java.diagnostics.healthcenter.agent.transport'], ['value', 'JRMP']]])
    setJvmCustomProperties(server, [[['name', 'com.ibm.diagnostics.healthcenter.jmx'], ['value', 'on']]])
    setJvmCustomProperties(server, [[['name', 'com.ibm.java.diagnostics.healthcenter.agent.ssl.keyStore'], ['value', '\${USER_INSTALL_ROOT}/config/cells/' + cell + '/healthcenter.jks']]])
    setJvmCustomProperties(server, [[['name', 'com.ibm.java.diagnostics.healthcenter.agent.ssl.keyStorePassword'], ['value', 'WebAS']]])
    setJvmCustomProperties(server, [[['name', 'com.ibm.java.diagnostics.healthcenter.agent.authentication.file'], ['value','\${USER_INSTALL_ROOT}/config/cells/' + cell + '/healthcenter/authentication.txt']]])
    setJvmCustomProperties(server, [[['name', 'com.ibm.java.diagnostics.healthcenter.agent.authorization.file'], ['value', '\${USER_INSTALL_ROOT}/config/cells/' + cell + '/healthcenter/authorization.txt']]])
    setJvmCustomProperties(server, [[['name', 'com.ibm.java.diagnostics.healthcenter.data.collection.level'], ['value', 'off']]])


print '+++ saving configuration +++'
result = AdminConfig.save()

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
/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -lang jython -username wasadmin -password passw0rd -f /tmp/enable-healthcenter.py
```

**Server: was855-1**

Restart all servers in all clusters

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

**Server: was855-1**

Creating a JKS truststore with public certificates

```
keytool -import -noprompt -file /tmp/root.cer -alias root -keystore /tmp/${WAS_CELL}-healthcenter-pub.jks -storepass ${HEALTHCENTER_KEYSTORE_PASSWORD} -storetype jks
keytool -import -noprompt -file /tmp/healthcenter.cer -alias healthcenter -keystore /tmp/${WAS_CELL}-healthcenter-pub.jks -storepass ${HEALTHCENTER_KEYSTORE_PASSWORD} -storetype jks
keytool -list -keystore /tmp/${WAS_CELL}-healthcenter-pub.jks -storepass ${HEALTHCENTER_KEYSTORE_PASSWORD}
```

**Server: was855-1**

Please distribute the output from the following command to users of Health Center including the keystore create in the previous step.

```
cat << EOF
Health Center username:          ${HEALTHCENTER_USERNAME}
Health Center password:          ${HEALTHCENTER_PASSWORD}
Health Center keystore:          /tmp/${WAS_CELL}-healthcenter-pub.jks
Health Center keystore password: ${HEALTHCENTER_KEYSTORE_PASSWORD}
EOF
```

**NB:** It's important to note, that when using the Health Center plugin for Eclipse, then connecting using SSL requires IBM JDK. The IBM JDK/JRE can be found as ZIP archives in the IBM WAS Java installation sources under the **native** directory.

### Install Health Center in Eclipse

**Server: workstation**

Download Eclipse, and install Eclipse

```
wget http://eclipse.bluemix.net/packages/oxygen/data/eclipse-java-oxygen-R-linux-gtk-x86_64.tar.gz -O /tmp/eclipse-java-oxygen-R-linux-gtk-x86_64.tar.gz
tar zxf /tmp/eclipse-java-oxygen-R-linux-gtk-x86_64.tar.gz -C /opt
```

**Server:**

Install Health Center plugin in Eclipse

```
/opt/eclipse/eclipse -debug -console -nosplash -application org.eclipse.equinox.p2.director -repository http://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/runtimes/tools/ -destination /opt/mat -installIU com.ibm.java.diagnostics.healthcenter.gui.feature.feature.group -consoleLog
```

### Performance Monitoring Infrastructure (PMI)

The [IBM WebSphere Application Server Performance Cookbook](https://publib.boulder.ibm.com/httpserv/cookbook/) have an [excellent page on how to set up, and use PMI](https://publib.boulder.ibm.com/httpserv/cookbook/WebSphere_Application_Server-WAS_Traditional-Performance_Monitoring.html)

**Server: was855-1**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/set_pmi_statistics_set.py"
# can either be 'none', 'basic', 'extended', 'all', or 'custom'. If using 'custom', then you must define the specific counters manually in ISC.
statisticSet = 'all'

cell = AdminControl.getCell()
managedNodeNames = AdminTask.listManagedNodes().splitlines()
for managedNodeName in managedNodeNames:
  print 'iterating through all servers in node ' + managedNodeName
  servers = AdminTask.listServers('[-serverType APPLICATION_SERVER -nodeName ' + managedNodeName + ']').splitlines()
  for server in servers:
    serverName = AdminConfig.showAttribute(server, 'name')
    print 'listing PMI services in server ' + serverName
    pmiServices = AdminConfig.list('PMIService', AdminConfig.getid('/Cell:' + cell + '/Node:' + managedNodeName + '/Server:' + serverName + '/')).splitlines()
    for pmiService in pmiServices:
      print pmiService
      print 'setting PMI statistics set to ' + statisticSet + ' on ' + managedNodeName + '/' + serverName
      result = AdminConfig.modify(pmiService, '[[synchronizedUpdate false] [enable true] [statisticSet ' + statisticSet + ' ]]') 
    perfPrivateMBean = AdminControl.queryNames('WebSphere:name=PerfPrivateMBean,node=' + managedNodeName + ',process=' + serverName + ',*')
    if perfPrivateMBean != '':
      result = AdminControl.invoke(perfPrivateMBean, 'setSynchronizedUpdate', '[false]')
      result = AdminControl.invoke(perfPrivateMBean, 'setStatisticSetID', '[' + statisticSet + ']') 

print '*** saving configuration ***'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/set_pmi_statistics_set.py"
```

**Server: was855-1**

Map wasmonitors LDAP group to monitor role, so members can read PMI data

```
cat > /tmp/map-wasmonitors-to-monitor-role.py << EOF
realmName = "ldap.example.com:636"
groupID = "wasmonitors"
groupDN = "cn=wasmonitors,ou=groups,o=example"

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
result = AdminTask.mapGroupsToAdminRole('[-roleName monitor -accessids [group:' + realmName + '/' + groupDN + '] -groupids [' + groupID + '@' + realmName + ']]')

print '******* saving configuration *******'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
result = AdminControl.invoke(dmgr, 'multiSync', '[false]')

print 'refreshing roles'
authGrpMgrDmgr = AdminControl.completeObjectName('WebSphere:type=AuthorizationGroupManager,process=dmgr,*')
result = AdminControl.invoke(authGrpMgrDmgr, 'refreshAll') 
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/map-wasmonitors-to-monitor-role.py"
```

### Application Response Measurement (ARM)

Ref [Application Response Measurement (ARM) / Request Metrics](https://publib.boulder.ibm.com/httpserv/cookbook/WebSphere_Application_Server-WAS_Traditional-Performance_Monitoring.html#WebSphere_Application_Server_Traditional-WAS_Performance_Monitoring-Application_Response_Measurement_ARM_Request_Metrics) in [WAS Performance Monitoring](https://publib.boulder.ibm.com/httpserv/cookbook/WebSphere_Application_Server-WAS_Traditional-Performance_Monitoring.html)

**Server: was855-1**

Enable ARM

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/enable_arm.py"
pmiRequestMetrics = AdminConfig.list('PMIRequestMetrics')
print 'enabling ARM, and setting destination to standard logs'
result = AdminConfig.modify(pmiRequestMetrics, '[[traceLevel "HOPS"] [armTransactionFactory ""] [dynamicEnable "true"] [enable "true"] [armType "ARM40"] [enableLog "true"] [enableARM "true"]]')

print '*** saving configuration ***'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/enable_arm.py"
```

**Server: was855-1**

Manage ARM filters

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/enable_arm_filters.py"
# Set filters to true to enable the specific filter
pmiRmFilterEnable = { 'EJB': 'false', 'URI': 'false', 'JMS': 'false', 'WEB_SERVICES': 'false', 'EXTENDED': 'false', 'SOURCE_IP': 'false'}

pmiRmFilters = AdminConfig.list('PMIRMFilter').splitlines()
for pmiRmFilter in pmiRmFilters:
  pmiRmFilterType = AdminConfig.showAttribute(pmiRmFilter, 'type')
  print 'setting Request Metrics Filter ' +  pmiRmFilterType + ' to ' + pmiRmFilterEnable.get(pmiRmFilterType)
  result = AdminConfig.modify(pmiRmFilter, '[[enable "' + pmiRmFilterEnable.get(pmiRmFilterType) + '" ]]')

print '*** saving configuration ***'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/enable_arm_filters.py"
```

**Server: was855-1**

Manage ARM filter values

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/set_arm_filters_values.py"
import re

def stringToList(str):
  str = re.sub('^\[\[','[',str)
  str = re.sub('^\[\[','[',str) 
  str = re.sub('\]\]$',']',str) 
  str = re.findall(r'\[([^]]*)\]',str)
  lst = []
  for strPair in str:
    lst.append(strPair.split(' '))
  return lst

def listPmiFilterValues():
  pmiRmFilters = AdminConfig.list('PMIRMFilter').splitlines()
  for pmiRmFilter in pmiRmFilters:
    pmiRmFilterType = AdminConfig.showAttribute(pmiRmFilter, 'type')
    filterValues = AdminConfig.showAttribute(pmiRmFilter, 'filterValues')
    filterValues = stringToList(filterValues)
    for filterValue in filterValues[0]:
      filterValueValue = AdminConfig.showAttribute(filterValue, 'value')
      filterValueEnable = AdminConfig.showAttribute(filterValue, 'enable')
      print pmiRmFilterType + ', ' + filterValueValue + ', ' + filterValueEnable

def setPmiFilterValue(type,value,enable):
  pmiRmFilters = AdminConfig.list('PMIRMFilter').splitlines()
  for pmiRmFilter in pmiRmFilters:
    pmiRmFilterType = AdminConfig.showAttribute(pmiRmFilter, 'type')
    if pmiRmFilterType == type:
      filterValues = AdminConfig.showAttribute(pmiRmFilter, 'filterValues')
      filterValues = stringToList(filterValues)
      for filterValue in filterValues[0]:
        filterValueValue = AdminConfig.showAttribute(filterValue, 'value')
        if filterValueValue == value:
          print 'setting existing ' + type + ' filter value, ' + value + ', to ' + enable
          result = AdminConfig.modify(filterValue, '[[enable "' + enable + '"] [value "' + value + '"]]')
          filterExist = 'true'
          return
      print 'creating new ' + type + ' filter value, ' + value + ', to ' + enable
      result = AdminConfig.create('PMIRMFilterValue', pmiRmFilter, '[[enable "' + enable + '"] [value "' + value + '"]]')

def removePmiFilterValue(type,value):
  pmiRmFilters = AdminConfig.list('PMIRMFilter').splitlines()
  for pmiRmFilter in pmiRmFilters:
    pmiRmFilterType = AdminConfig.showAttribute(pmiRmFilter, 'type')
    if pmiRmFilterType == type:
      filterValues = AdminConfig.showAttribute(pmiRmFilter, 'filterValues')
      filterValues = stringToList(filterValues)
      for filterValue in filterValues[0]:
        filterValueValue = AdminConfig.showAttribute(filterValue, 'value')
        if filterValueValue == value:
          print 'removing existing ' + type + ' filter value, ' + value
          result = AdminConfig.remove(filterValue)
          return
      print 'no existing ' + type + ' filter value, ' + value + ' was found'

setPmiFilterValue('URI','/snoop','true')
setPmiFilterValue('URI','/wps','true')
#removePmiFilterValue('URI','/wps')

print '*** saving configuration ***'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node

pmiRequestMetrics = AdminConfig.list('PMIRequestMetrics')
pmiRequestMetricsEnable = AdminConfig.showAttribute(pmiRequestMetrics, 'enable')
if pmiRequestMetricsEnable != 'true':
  print 'ARM is not enabled, please run the set_arm_filters.py script to enable'
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/set_arm_filters_values.py"
```

**Server: was855-1**

Restart all servers in all clusters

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

**Server: was855-1**

ARM is quite heavy, so here's how to disable ARM. Remember to restart the cluster afterwards.

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/disable_arm.py"
pmiRequestMetrics = AdminConfig.list('PMIRequestMetrics')
print 'disabling ARM'
result = AdminConfig.modify(pmiRequestMetrics, '[[traceLevel "HOPS"] [armTransactionFactory ""] [dynamicEnable "true"] [enable "false"] [armType "ARM40"] [enableLog "false"] [enableARM "false"]]')

print '*** saving configuration ***'
result = AdminConfig.save()

print '+++ synchronizing configuration +++'
dmgr = AdminControl.completeObjectName('type=DeploymentManager,*')
nodes = AdminControl.invoke(dmgr, 'syncActiveNodes', 'true')
print 'the following nodes have been synchronized:'
for node in nodes.splitlines():
  print ' - ' + node
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/enable_arm.py"
```

### PerfServlet

The PerfServlet allows a user to access PMI data through a simple HTTP request. Except for the help page, all data is returned as XML data.

PerfServlet is also a key component to monitor WAS servers through Nagios with the [perfservmon](https://github.com/dvarounis/perfservmon) plugin,

**Server: was855-1**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/install-PerfServletApp.ear.py"
realmName = "ldap.example.com:636"
perfServletAppMonitorGroupDN = 'cn=wasmonitors,ou=groups,o=example'
perfServletAppMonitorGroupCN = 'wasmonitors'

import os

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

applicationInstalled = 'false'
applications = AdminApp.list().splitlines()
for application in applications:
  if application == 'perfServletApp':
    print 'perfServletApp is already installed'
    applicationInstalled = 'true'

if applicationInstalled == 'false':
  result = AdminApp.install(os.environ['WAS_HOME'] + '/installableApps/PerfServletApp.ear', '[ -appname perfServletApp -MapModulesToServers [[ perfservlet perfServletApp.war,WEB-INF/web.xml ' + mapModulesToServers + ' ]]]' ) 

print '+++ saving configuration +++'
result = AdminConfig.save()

print 'map wasmonitor to monitor role'
result = AdminApp.edit('perfServletApp', '[ -MapRolesToUsers [[ monitor AppDeploymentOption.No AppDeploymentOption.No "" ' + perfServletAppMonitorGroupCN + ' AppDeploymentOption.No "" group:' + realmName + '/' + perfServletAppMonitorGroupDN + ' ]]]')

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

print 'starting perfServletApp'
applicationManagers=AdminControl.queryNames('type=ApplicationManager,process=*,*').splitlines()
for applicationManager in applicationManagers:
  result = AdminControl.invoke(applicationManager, 'startApplication', '[perfServletApp]') 
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/install-PerfServletApp.ear.py"
```

**Server: was855-1**

You can open the PerfServlet help page with the following URL in a browser,  https://was855-1.example.com/wasPerfTool/servlet/perfservlet?action=help

But all other queries returns XML, so for instance Firefox will just show a blank page until you ask to see the source.

I recommend to use "curl" to retrieve the data, and to dump all statistics in set (as well as using xmllint to format the output), you can run

```
curl \
 --url https://ihs855-1.dmz.example.com:443/wasPerfTool/servlet/perfservlet?refreshConfig=true \
 --noproxy "*" \
 -u wasmonitor:passw0rd \
 --insecure \
 --silent | xmllint --format - > was855-1Cell01.xml
```

**Server: was855ihs-1, was855ihs-2**

#### Allow only internal IP's access to PerfServlet

Add the following to httpd.conf.include on IHS'es (adjust the network range obviously)

```
# Prevent public access to PerfServlet
<Location /wasPerfTool>
    Order deny,allow
    Deny from all
    Allow from 172.16.226.0/255.255.255.0
</Location>
```

### Nagios monitoring

Nagios is of course a 3rd party FOSS monitoring solution. Its expected that Nagios is already installed, and configured. So I'll just show how to add hosts, and services.

A prerequisite for perfservmon is Python 2.7. For later distributions like SLES 12, RHEL 7., and Ubuntu 14.04 and up, this is not a problem. But older distros such as SLES11 only includes Python 2.6. So I'll also include a short guide on how to download, compile, and install on the SLES 11.

For more information on how to configure perfservmon, I refer to the [perfservmon GitHub page](https://github.com/dvarounis/perfservmon).

**Server: was855-1, was855-2**

#### Alternative installation of Python 2.7.12 on SLES 11 SP4

Install prerequisite packages

```
zypper install -y -t pattern sdk_c_c++
zypper install -y readline-devel openssl-devel gmp-devel ncurses-devel gdbm-devel zlib-devel expat-devel libGL-devel tk tix gcc-c++ libX11-devel glibc-devel bzip2 tar tcl-devel tk-devel pkgconfig tix-devel bzip2-devel sqlite-devel autoconf db4-devel libffi-devel valgrind-devel libbz2-devel
```

Download, extract, compile, and install Python 2.7

```
cd /usr/src/
wget http://python.org/ftp/python/2.7.12/Python-2.7.12.tgz
tar xvfz Python-2.7.12.tgz
cd Python-2.7.12
./configure --prefix=/opt/python2.7 --enable-shared
make
make altinstall
echo "/opt/python2.7/lib" >> /etc/ld.so.conf.d/opt-python2.7.conf
ldconfig
cd ..
rm -rf Python-2.7.12
```

**Server: was855-1, was855-2**

#### Install Nagios plugin under NRPE

```
zypper install -y nagios-nrpe
```

**Server: was855-1, was855-2**

#### Download perfservmon

```
wget -O /usr/lib/nagios/plugins/perfservmon.py https://raw.githubusercontent.com/atterdag/perfservmon/master/perfservmon.py
chmod +x /usr/lib/nagios/plugins/perfservmon.py
```

**Server: was855-1, was855-2**

#### Change the interpreter for perfservmon

```
sed -i 's|/usr/bin/python|/opt/python2.7/bin/python2.7|' /usr/lib/nagios/plugins/perfservmon.py
```

**Server: was855-1, was855-2**

#### Lets just set some variable which describes the WAS cell

```
export HISTCONTROL=ignoreboth
host=ihs855-1.dmz.example.com
port=443
protocol=https
cell=was855-1Cell01
node=was855-1Node01
wasserver=
server=server1
username=wasmonitor
 password=passw0rd
```

**Server: was855-1, was855-2**

#### Test that plugin works by retrieving values from perfServlet through the IHS

```
su - nagios -s /bin/sh -c "/usr/lib/nagios/plugins/perfservmon.py -C $cell retrieve -N $host -P $port -H $protocol -u $username -p $password"
```

Which should give the output:

```
OK - PerfServlet Data refreshed on Sat Dec 10 00:54:12 2016
```

**Server: was855-1, was855-2**

#### Test that database contains HEAP data

```
su - nagios -s /bin/sh -c "/usr/lib/nagios/plugins/perfservmon.py -C $cell show -n $node -s $server -M Heap -c 95 -w 75"
```

Which should give an output like

```
OK - Heap Usage: 580/1536 MB (37%)
```

**Server: was855-1, was855-2**

#### Add collector (retrieve) command to NRPE configuration

```
cat >> /etc/nagios/nrpe.cfg << EOT
command[check_perfserv_retriever]=/usr/lib/nagios/plugins/perfservmon.py -C $cell retrieve -N $host -P $port -H $protocol -u $username -p $password
EOT
```

**Server: was855-1, was855-2**

#### Add generic check commands to NRPE configuration

```
for metric in WebContainer ORB Heap LiveSessions; do
  metric_lowercase=$(echo $metric | tr '[:upper:]' '[:lower:]')
  cat >> /etc/nagios/nrpe.cfg << EOT
command[check_perfserv_show_${metric_lowercase}]=/usr/lib/nagios/plugins/perfservmon.py -C $cell show -n $node -s $server -M $metric -c 95 -w 75
EOT
done
```

**Server: was855-1, was855-2**

#### Add DBConnectionPool check command for jdbc/appdbDS to NRPE configuration

```
cat >> /etc/nagios/nrpe.cfg << EOT
command[check_perfserv_show_dcp_appdbDS]=/usr/lib/nagios/plugins/perfservmon.py -C $cell show -n $node -s $server -M DBConnectionPool -j jdbc/appdbDS -c 95 -w 75
EOT
```

**Server: was855-1, was855-2**

#### Add SIBDestinations check command for jms/iwkBus to NRPE configuration

```
cat >> /etc/nagios/nrpe.cfg << EOT
command[check_perfserv_show_sib_iwktp]=/usr/lib/nagios/plugins/perfservmon.py -C $cell show -n $node -s $server -M SIBDestinations -d IWK.Topic.Space -c 95 -w 75
command[check_perfserv_show_sib_iwkq]=/usr/lib/nagios/plugins/perfservmon.py -C $cell show -n $node -s $server -M SIBDestinations -d IWKQueue4IWKBus -c 95 -w 75
EOT
```

**Server: was855-1, was855-2**

#### Add Nagios server to connect to NRPE daemon

```
sed -i 's|allowed_hosts=.*|allowed_hosts=172.16.226.20|' /etc/nagios/nrpe.cfg
```

**Server: was855-1, was855-2**

#### Reload NRPE configuration

```
service nrpe reload
```

**Server: was855-1, was855-2**

#### Check the nrpe is running

```
lsof -i | grep nrpe
```

**Server: nagios server**

#### Adding checks on Nagios server

Create host variables for was855-1, and was855-2

```
host_one=was855-1
host_two=was855-2

cat > /etc/nagios3/conf.d/was855-1-host_nagios2.cfg << EOF

define host{
        use                     generic-host            ; Name of host template to use
        host_name               $host_one
        alias                   Portal Primary Node
        address                 was855-1.example.com
        }
EOF

cat > /etc/nagios3/conf.d/$host_two-host_nagios2.cfg << EOF

define host{
        use                     generic-host            ; Name of host template to use
        host_name               $host_two
        alias                   Portal Additional Node
        address                 $host_two.example.com
        }
EOF
```

**Server: nagios server**

#### Add service checks to collect data

```
cat >> /etc/nagios3/conf.d/services_nagios2.cfg << EOT

define service {
        use                             generic-service
        host_name                       $host_one,$host_two
        service_description             Collect PerfServlet data from Cell
        check_command                   check_nrpe_1arg!check_perfserv_retriever
        }

define service{
        use                             generic-service
        host_name                       $host_one,$host_two
        service_description             WAS HEAP usage
        check_command                   check_nrpe_1arg!check_perfserv_show_heap
        }

define service{
        use                             generic-service
        host_name                       $host_one,$host_two
        service_description             WAS WebContainer usage
        check_command                   check_nrpe_1arg!check_perfserv_show_webcontainer
        }

define service{
        use                             generic-service
        host_name                       $host_one,$host_two
        service_description             WAS ORB usage
        check_command                   check_nrpe_1arg!check_perfserv_show_orb
        }

define service{
        use                             generic-service
        host_name                       $host_one,$host_two
        service_description             WAS LiveSessions usage
        check_command                   check_nrpe_1arg!check_perfserv_show_livesessions
        }

define service{
        use                             generic-service
        host_name                       $host_one,$host_two
        service_description             WAS DBConnectionPool for jdbc/wpdbDS usage
        check_command                   check_nrpe_1arg!check_perfserv_show_dcp_wpdbDS
        }

define service{
        use                             generic-service
        host_name                       $host_one,$host_two
        service_description             WAS SIB destination for IWK.Topic.Space usage
        check_command                   check_nrpe_1arg!check_perfserv_show_sib_iwktp
        }

define service{
        use                             generic-service
        host_name                       $host_one,$host_two
        service_description             WAS SIB destination for IWKQueue4IWKBus usage
        check_command                   check_nrpe_1arg!check_perfserv_show_sib_iwkq
        }

EOT
```

**Server: nagios server**

#### Check Nagios configuration

```
nagios3 -v /etc/nagios3/nagios.cfg
```

**Server: nagios server**

#### Restart Nagios

```
service nagios3 restart
```

### Dynamic Cache Monitor

This application allows you to investigate how caches are used on the cell - Its really helpful!

**Server: files**

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/install-CacheMonitor.ear.py"
realmName = "ldap.example.com:636"
cacheMonitorAdministratorGroupDN = 'cn=wasmonitors,ou=groups,o=example'
cacheMonitorAdministratorGroupCN = 'wasmonitors'

import os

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

applicationInstalled = 'false'
applications = AdminApp.list().splitlines()
for application in applications:
  if application == 'Dynamic Cache Monitor':
    print '"Dynamic Cache Monitor" is already installed'
    applicationInstalled = 'true'

if applicationInstalled == 'false':
 result = AdminApp.install(os.environ['WAS_HOME'] + '/installableApps/CacheMonitor.ear', '[ -appname "Dynamic Cache Monitor" -MapModulesToServers [[ "Dynamic Cache Monitor" CacheMonitor.war,WEB-INF/web.xml ' + mapModulesToServers + ' ]]]' )

print '+++ saving configuration +++'
result = AdminConfig.save()

print 'map wasmonitor to administrator role'
result = AdminApp.edit('Dynamic Cache Monitor', '[ -MapRolesToUsers [[ administrator AppDeploymentOption.No AppDeploymentOption.No "" ' + cacheMonitorAdministratorGroupCN + ' AppDeploymentOption.No "" group:' + realmName + '/' + cacheMonitorAdministratorGroupDN + ' ]]]' ) 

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

print 'starting Dynamic Cache Monitor'
applicationManagers=AdminControl.queryNames('type=ApplicationManager,process=*,*').splitlines()
for applicationManager in applicationManagers:
  result = AdminControl.invoke(applicationManager, 'startApplication', '["Dynamic Cache Monitor"]') 
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/install-CacheMonitor.ear.py"
```

**Server: was855ihs-1, was855ihs-2**

#### Allow only internal IP's access to Dynamic Cache Monitor

Add the following to httpd.conf.include on IHS'es (adjust the network range obviously)

```
# Prevent public access to Dynamic Cache Monitor
<Location /cachemonitor>
    Order deny,allow
    Deny from all
    Allow from 172.16.226.0/255.255.255.0
</Location>
```

**Server: client**

The cache monitor can now be reached on https://was855.example.com/cachemonitor/

### Wsadminlib

[Wsadminlib](https://github.com/wsadminlib/wsadminlib) is not a troubleshooting tool, but a really useful tool WAS administration. It can be freely downloaded from [IBM's repos on GitHub](http://ibm.github.io/).

**Server: files**

Download, and place on file server

```
mkdir -p /srv/install/wsadminlib
wget -O /srv/install/wsadminlib/wsadminlib-master.zip https://github.com/wsadminlib/wsadminlib/archive/master.zip
```

**Server: was855-1**

Wsadminlib can be used towards any server. But its used predominantly on the DMGR server.

```
unzip -d /opt/IBM/ /net/files/srv/install/wsadminlib/wsadminlib-master.zip
```

**Server: was855-1**

Just add an execfile statement in your script to include functions from wsadminlib as in the example below:

```
cat > /tmp/test-wsadminlib.py << EOF
execfile('/opt/IBM/wsadminlib-master/bin/wsadminlib.py')
connected = isConnected()
if connected == 1:
  connType = getConnType()
  env = whatEnv()
  print 'wsadmin is connected to server using ' + connType + ' in a ' + env + ' environment'
else:
  print 'wsadmin is not connected to server'

EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/test-wsadminlib.py"
```

# Updating environment

## Update latest Installation Manager to 1.8.2.0

**Server: was855-1 was855-2 ihs855-1 ihs855-2 edge85-1 edge85-2**

You need to download both 1.8.0.0 to get an installer for 1.8.0.0, and the 1.8.2.0 fix pack.

```
/opt/IBM/InstallationManager/eclipse/tools/imcl install com.ibm.cic.agent\
 -acceptLicense\
 -eclipseLocation /opt/IBM/InstallationManager\
 -installationDirectory /opt/IBM/InstallationManager\
 -installFixes none\
 -log /tmp/update-im1820-log.xml\
 -nl en\
 -record /tmp/update-im1820-response.xml\
 -repositories /net/files/srv/install/imfps/1820\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

## Updating WebSphere Application Server components to 8.5.5.11

WAS components cannot be updated while any servers run on the server being updated. However you don’t have to stop the entire cluster, but should only bring down one server, and then start up the servers after the FP installation have completed.

### Updating application servers

**Server: was855-1, was855-2**

#### Stopping WebSphere Application Server node servers

```
/etc/init.d/${HOSTNAME}-C-Node01-server1_was.init stop
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init stop
```

**Server: was855-1**

#### Stopping dmgr node server

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init stop
```

**Server: was855-1 was855-2**

#### Installing IBM WebSphere Application Server 8.5.5.11

```
imcl install com.ibm.websphere.ND.v85\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -installFixes none\
 -log /tmp/install-was85511-log.xml\
 -nl en\
 -record /tmp/install-was85511-response.xml\
 -repositories /net/files/srv/install/wasfps/85511/was\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

**Server: was855-1 was855-2**

#### Installing IBM WebSphere SDK Java 7.0.9.60

```
imcl install com.ibm.websphere.IBMJAVA.v70\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -installFixes none\
 -log /tmp/install-ibmjava70960-log.xml\
 -nl en\
 -record /tmp/install-ibmjava70960-response.xml\
 -repositories /net/files/srv/install/ibmwasjava/70960\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

**Server: was855-1 was855-2**

#### Installing IBM WebSphere SDK Java 7.1.3.60

```
imcl install com.ibm.websphere.IBMJAVA.v71\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/AppServer\
 -installFixes none\
 -log /tmp/install-ibmjava71360-log.xml\
 -nl en\
 -record /tmp/install-ibmjava71360-response.xml\
 -repositories /net/files/srv/install/ibmwasjava/71360\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -showVerboseProgress
```

**Server: was855-1 was855-2**

#### Installing IBM WebSphere SDK Java 8.0.3.20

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

**Server: was855-1**

#### Ensure that DMGR profile are owned my was:was

```
chown -R was:was /opt/IBM/WebSphere/AppServer/profiles/Dmgr01
```

**Server: was855-1 was855-2**

#### Ensure that application server profiles are owned my was:was

```
chown -R was:was /opt/IBM/WebSphere/AppServer/profiles/AppSrv01
```

**Server: was855-1 was855-2**

#### Updating unrestricted JCE policy files to support 4K key sizes

If your application server needs to talk to services using a SSL keysize of more than 2K, then you need to install the [IBM Unrestricted JCE Policy files](https://www14.software.ibm.com/webapp/iwm/web/reg/pick.do?source=jcesdk&lang=en_US) (pick the "Java 5.0 SR16, Java 6 SR13, Java 6 SR5 (J9 VM2.6), Java 7 SR4, Java 8 GA, and all later releases"), otherwise you'll experience this error, [SSLKeyException: RSA premaster secret error Caused by InvalidKeyException](http://www-01.ibm.com/support/docview.wss?uid=swg21663373).

So each time you have updated the IBM WebSphere SDK Java, you also need to override the default policy files with the ones from unrestrictedpolicyfiles.zip, downloaded from the link above

Java 1.6

```
unzip -o -d /opt/IBM/WebSphere/AppServer/java/jre/lib/security/ /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

Java 1.7

```
unzip -o -d /opt/IBM/WebSphere/AppServer/java_1.7_64/jre/lib/security/ /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

Java 1.7.1

```
unzip -o -d /opt/IBM/WebSphere/AppServer/java_1.7.1_64/jre/lib/security/ /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

Java 1.8

```
unzip -o -d /opt/IBM/WebSphere/AppServer/java_1.8_64/jre/lib/security/ /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

**Server: was855-1**

#### Clean up Dmgr01 profile after fix installation

```
rm -fr /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/temp/* \
 /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/wstemp/* \
 /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/temp/*
su - was -s /bin/sh -c /opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/osgiCfgInit.sh
```

**Server: was855-1 was855-2**

#### Clean up AppSrv01 profile

```
rm -fr /opt/IBM/WebSphere/AppServer/profiles/AppSrv01/temp/* \
 /opt/IBM/WebSphere/AppServer/profiles/AppSrv01/wstemp/* \
 /opt/IBM/WebSphere/AppServer/profiles/AppSrv01/config/temp/*
su - was -s /bin/sh -c /opt/IBM/WebSphere/AppServer/profiles/AppSrv01/bin/osgiCfgInit.sh
```

**Server: was855-1**

#### Starting DMGR server

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init start
```

**Server: was855-2**

#### Starting nodeagent, and application servers

```
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init start
/etc/init.d/${HOSTNAME}-C-Node01-server1_was.init start
```

### Updating web frontends

**Server: ihs855-1 ihs855-2**

#### Stop servers

```
/etc/init.d/ihs stop
/etc/init.d/ihs-admin stop
```

**Server: ihs855-1 ihs855-2**

#### Installing IBM HTTP Server 8.5.5.11

```
imcl install com.ibm.websphere.IHS.v85\
 -acceptLicense\
 -installationDirectory /opt/IBM/HTTPServer\
 -installFixes none\
 -log /tmp/install-ihs85511-log.xml\
 -nl en\
 -record /tmp/install-ihs85511-response.xml\
 -repositories /net/files/srv/install/wasfps/85511/wassup\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -showVerboseProgress
```

**Server: ihs855-1 ihs855-2**

#### Installing IBM WebSphere Plugin 8.5.5.11

```
imcl install com.ibm.websphere.PLG.v85\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/Plugins\
 -installFixes none\
 -log /tmp/install-plg85511-log.xml\
 -nl en\
 -record /tmp/install-plg85511-response.xml\
 -repositories /net/files/srv/install/wasfps/85511/wassup\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -showVerboseProgress
```

**Server: ihs855-1 ihs855-2**

#### Install unrestricted JCE policy files

```
unzip -o -d /opt/IBM/HTTPServer/java/jre/lib/security/ /net/files/srv/install/unrestricted_jce/unrestrictedpolicyfiles.zip
```

**Server: ihs855-1 ihs855-2**

#### Start servers

```
/etc/init.d/ihs start
/etc/init.d/ihs-admin start
```

**Server: ihs855-1 ihs855-2**

#### Installing IBM WebSphere Toolbox 8.5.5.11

```
imcl install com.ibm.websphere.WCT.v85\
 -acceptLicense\
 -installationDirectory /opt/IBM/WebSphere/Toolbox\
 -installFixes none\
 -log /tmp/install-wct85511-log.xml\
 -nl en\
 -record /tmp/install-wct85511-response.xml\
 -repositories /net/files/srv/install/wasfps/85511/wct\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -showVerboseProgress
```

### Updating load balancers

**Server: edge85-1 edge85-2**

#### Stop servers

```
/etc/init.d/edge-ulb stop
```

**Server: edge85-1 edge85-2**

#### Installing IBM WebSphere Edge ULB 8.5.5.11

```
imcl install com.ibm.websphere.EDGELBIPV4IPV6.v85\
 -acceptLicense\
 -eclipseLocation /opt/IBM/WebSphere/Edge/ULB\
 -installationDirectory /opt/IBM/WebSphere/Edge/ULB\
 -log /tmp/install-edgeulb85511-log.xml\
 -nl en\
 -record /tmp/install-edgeulb85511-response.xml\
 -repositories /net/files/srv/install/edge/8500/lb/ipv6/disk1,\
/net/files/srv/install/wasfps/85511/edge/lb/ipv6\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false\
 -showVerboseProgress
```

**Server: edge85-1 edge85-2**

#### Start servers

```
/etc/init.d/edge-ulb start
```

## Updating database client

### Installing DB2 Runtime Client 10.5.0.7

**Server: was855-1, was855-2**

#### Stopping AppSrv01 node servers

```
/etc/init.d/${HOSTNAME}-C-Node01-server1_was.init stop
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init stop
```

**Server: was855-1**

#### Stopping dmgr node server

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init stop
```

**Server: was855-1 was855-2**

#### Installing DB2 10.5.0.7 Universal Fixpack

```
/net/files/srv/install/db2fps/10507/linux64/universal/installFixPack -b /opt/ibm/db2/V10.5 -n
```

**Server: was855-1**

#### Starting dmgr node server

```
/etc/init.d/${HOSTNAME}-A-CellManager01-dmgr_was.init start
```

**Server: was855-1, was855-2**

#### Starting AppSrv01 node servers

```
/etc/init.d/${HOSTNAME}-B-Node01-nodeagent_was.init start && \
/etc/init.d/${HOSTNAME}-C-Node01-server1_was.init start
```

## Links

- [WAS 8.5.5 Product Documentation](https://www-01.ibm.com/support/knowledgecenter/SSEQTP_8.5.5/as_ditamaps/was855_welcome_base_dist_iseries.html?lang=en)
- [WP/WCM 8.5 Product Documentation](https://www-01.ibm.com/support/knowledgecenter/SSHRKX_8.5.0/welcome/wp_welcome.html?lang=en)
- [Fixpacks and fixes for Portal](http://www-01.ibm.com/support/docview.wss?uid=swg27007603)

/
