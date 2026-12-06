# IBM DB2 AWSE 11.1 Console Installation

*Installing IBM DB2 Advanced Workgroup Server Edition 11.1.0.1, configure DB2 Native Encryption, high availability disaster recovery (HADR), and Tivoli System Automation (TSA) using only commands on SuSE Linux Enterprise Server 12 SP2*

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

| **Purpose**                    | **User name** | **Password** |
|--------------------------------|---------------|--------------|
| DB2 instance user              | db2inst1      | passw0rd     |
| DB2 administration server user | dasusr1       | passw0rd     |
| DB2 fenced user                | db2fenc1      | passw0rd     |
| DB2 runtime user               | db2run1       | passw0rd     |
| DB2 privileged user            | db2usr1       | passw0rd     |

#### General Group Informations

| **Purpose**                     | **Group name** | **Members**        |
|---------------------------------|----------------|--------------------|
| DB2 instances users             | db2iadm1       | db2inst1, db2fenc1 |
| DB2 Administration Server users | dasadm1        | dasusr1            |
| DB2 Fenced users                | db2fadm1       | db2fenc1           |
| DB2 runtime users               | db2irun1       | db2irun1           |
| DB2 privileged users            | db2iusr1       | db2irun1           |

## Network Environment:

### Nodes:

| **Purpose**  | **FQDN**               | **Aliases**     |
|--------------|------------------------|-----------------|
| DB2 server 1 | db2111-1.example.com   |                 |
| DB2 server 2 | db2111-2.example.com   |                 |
| Cluster IP   | db2111.dmz.example.com | db2.example.com |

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
| db2111 | 172.16.226.28 |  |  |
| db2111-1 | 172.16.226.26 |  |  |
| db2111-2 | 172.16.226.27 |  |  |

## Database Instances:

### db2111-1/db2inst1:

#### General:

| **Host name:** | db2111-1.example.com |
|----------------|----------------------|
| **Port:**      | 50001                |
| **Name:**      | db2inst1             |
| **Password:**  | passw0rd             |

#### Other databases:

| **Database:** | **HADR partner:** | **Runtime User:** | **Runtime Password:** |
|---------------|-------------------|-------------------|-----------------------|
| TOOLSDB       | NO                | db2inst1          | passw0rd              |
| HADRDB        | db2111-2/db2inst1 | db2inst1          | passw0rd              |

#### Instance configurations

| **Context** | **Setting**         | **Value**                    |
|-------------|---------------------|------------------------------|
| ADMIN       | DASADM_GROUP        | dasadm1                      |
| ADMIN       | SCHED_ENABLE        | ON                           |
| ADMIN       | SMTP_SERVER         | smtp                         |
| ADMIN       | TOOLSCAT_INST       | db2inst1 TOOLSCAT_DB TOOLSDB |
| db2set      | DB2_EVALUNCOMMITTED | YES                          |
| db2set      | DB2_INLIST_TO_NLJN  | YES                          |
| DBM         | query_heap_sz       | 32768                        |
| DBM         | maxagents           | 500                          |
| DBM         | sheapthres          | 0                            |

#### Instance listening ports

| **Port Name**            | **Port**  |
|--------------------------|-----------|
| DB2_db2inst1             | 60000/tcp |
| DB2_db2inst1_1           | 60001/tcp |
| DB2_db2inst1_2           | 60002/tcp |
| DB2_db2inst1_END         | 60003/tcp |
| db2c_db2inst1            | 50001/tcp |
| DB2_db2inst1_hadrdb_hadr | 55001/tcp |

### db2111-2/db2inst1:

#### General:

| **Host name:** | db2111-2.example.com |
|----------------|----------------------|
| **Port:**      | 50001                |
| **Name:**      | db2inst1             |
| **Password:**  | passw0rd             |

#### Other databases:

| **Database:** | **HADR partner:** | **Runtime User:** | **Runtime Password:** |
|---------------|-------------------|-------------------|-----------------------|
| TOOLSDB       | NO                | db2inst1          | passw0rd              |
| HADRDB        | db2111-1/db2inst1 | db2inst1          | passw0rd              |

#### Instance configurations

| **Context** | **Setting**         | **Value**                    |
|-------------|---------------------|------------------------------|
| ADMIN       | DASADM_GROUP        | dasadm1                      |
| ADMIN       | SCHED_ENABLE        | ON                           |
| ADMIN       | SMTP_SERVER         | smtp                         |
| ADMIN       | TOOLSCAT_INST       | db2inst1 TOOLSCAT_DB TOOLSDB |
| db2set      | DB2_EVALUNCOMMITTED | YES                          |
| db2set      | DB2_INLIST_TO_NLJN  | YES                          |
| DBM         | query_heap_sz       | 32768                        |
| DBM         | maxagents           | 500                          |
| DBM         | sheapthres          | 0                            |

#### Instance listening ports

| **Port Name**            | **Port**  |
|--------------------------|-----------|
| DB2_db2inst1             | 60000/tcp |
| DB2_db2inst1_1           | 60001/tcp |
| DB2_db2inst1_2           | 60002/tcp |
| DB2_db2inst1_END         | 60003/tcp |
| db2c_db2inst1            | 50001/tcp |
| DB2_db2inst1_hadrdb_hadr | 55001/tcp |

# Security:

### LDAP

| **LDAP host name:**   | ldap.example.com             |
|-----------------------|------------------------------|
| **LDAP port:**        | 636                          |
| **LDAP Type**         | IDS                          |
| **BaseDN:**           | o=example                    |
| **Bind DN:**          | cn=ldapbind,ou=DSA,o=example |
| **Bind DN Password:** | passw0rd                     |
| **User Filter:**      | (objectclass=inetOrgPerson)  |
| **Group Filter:**     | (objectclass=groupOfNames)   |

### Mail

| **Mail exchange host:** | smtp.example.com |
|-------------------------|------------------|
| **MX user:**            |                  |
| **MX user password:**   |                  |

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

All commands are run as root unless otherwise specified. Of you are comfortable becoming root using `sudo -i`, and then run all commands as such, then imagine if you would, that all commands are prefixed with a `sudo -i`.

## Common configuration, and installations for all nodes

### OS preparation

**Server: db2111-1, db2111-2**

Disable apparmor - Either disable it entirely or put it in complain mode

```
yast apparmor
```

**Server: db2111-1, db2111-2**

Disable firewall

```
yast firewall disable
yast firewall startup manual
```

**Server: db2111-1, db2111-2**

Increase “number of files open” limit for root

```
mkdir /etc/security/limits.d
cat > /etc/security/limits.d/root.conf << EOF
root             soft   nofile           20000
root             hard   nofile           20000
EOF

logout
```

And log in again

**Server: db2111-1, db2111-2**

Use BASH!

```
bash
```

**Server: db2111-1, db2111-2**

Setup an alias for l

```
alias l='ls -aFl'
```

**Server: db2111-1, db2111-2**

Ensure sufficient space is available on /opt

```
lvextend -L5G system/opt
xfs_growfs /opt
```

**Server: db2111-1, db2111-2**

Ensure sufficient space is available on /home

```
lvextend -L2G system/home
xfs_growfs /home
```

**Server: db2111-1, db2111-2**

Ensure sufficient space is available on /tmp

```
lvextend -L+512M system/tmp
xfs_growfs /tmp
```

**Server: db2111-1, db2111-2**

Install required packages

```
zypper install -y libaio1 libstdc++6-32bit pam-32bit 
```

### Installing IBM DB2 AWSE

**Server: db2111-1, db2111-2**

Install DB2 Advanced Workgroup Server Edition (AWSE) 11.1 GA (11.1.0.0)

```
/net/files/srv/install/db2awse/1110/linux64/server_awse_o/db2_install -b /opt/ibm/db2/V11.1 -p SERVER -n
```

**Server: db2111-1, db2111-2**

Update to fixpack 1

```
/net/files/srv/install/db2fps/11101/universal/installFixPack -b /opt/ibm/db2/V11.1 -n
```

**Server: db2111-1, db2111-2**

You can also install a later fixpack directly

```
/net/files/srv/install/db2fps/11101/universal/db2_install -b /opt/ibm/db2/V11.1 -p SERVER -y -n
```

**Server: db2111-1, db2111-2**

Install DB2 WSE license

```
/opt/ibm/db2/V11.1/adm/db2licm -a /net/files/srv/install/db2lic/111/awse_c/db2/license/db2awse_c.lic
```

### Create the global DB2 configuration

**Server: db2111-1, db2111-2**

#### Create DB2 administrative accounts

Create the DB2 common groups

```
groupadd -g 1000 dasadm1
groupadd -g 1001 db2fadm1
groupadd -g 1002 db2iadm1
```

Create the DB2 administration server (DAS) user

```
yast users add username=dasusr1 uid=1000 password=passw0rd gid=1000 type=local
```

Create a DB2 fenced user

```
yast users add username=db2fenc1 uid=1001 password=passw0rd gid=1001 type=local
```

**Server: db2111-1, db2111-2**

Create a DAS instance

```
/opt/ibm/db2/V11.1/instance/dascrt -u dasusr1
```

**Server: db2111-1, db2111-2**

Enable DB2 fault monitor

```
/opt/ibm/db2/V11.1/bin/db2fmcu -u -p /opt/ibm/db2/V11.1/bin/db2fmcd
telinit q
```

**Server: db2111-1, db2111-2**

#### Create some day-to-day users, and groups

Create some DB2 groups

```
groupadd -g 1003 db2iusr1
groupadd -g 1004 db2irun1
```

Add DB2 runtime user, and normal DB2 user to DB2 server

```
yast users add username=db2usr1 uid=1003 password=passw0rd grouplist=db2iusr1 type=local
yast users add username=db2run1 uid=1004 password=passw0rd grouplist=db2irun1 type=local
```

### Create the first DB2 database instance

**Server: db2111-1, db2111-2**

Add the instance user, db2inst1

```
yast users add username=db2inst1 uid=1002 password=passw0rd gid=1002 grouplist=db2iadm1,dasadm1 type=local
```

**Server: db2111-1, db2111-2**

Define ulimits for instance user

```
cat > /etc/security/limits.d/db2inst1.conf << EOF
db2inst1             soft   nofile           20000
db2inst1             hard   nofile           20000
EOF
```

**Server: db2111-1, db2111-2**

Add the following ports to /etc/services

```
cat >> /etc/services << EOT
DB2_db2inst1    60000/tcp
DB2_db2inst1_1  60001/tcp
DB2_db2inst1_2  60002/tcp
DB2_db2inst1_END        60003/tcp
db2c_db2inst1   50001/tcp
EOT
```

**Server: db2111-1, db2111-2**

Create the instance

```
/opt/ibm/db2/V11.1/instance/db2icrt -p db2c_db2inst1 -s WSE -u db2fenc1 db2inst1
```

**Server: db2111-1, db2111-2**

Configure DB2 Fault Monitor for instance

```
/opt/ibm/db2/V11.1/bin/db2fm -i db2inst1 -f on
/opt/ibm/db2/V11.1/bin/db2fm -i db2inst1 -a on
/opt/ibm/db2/V11.1/bin/db2fm -i db2inst1 -T 100/200
/opt/ibm/db2/V11.1/bin/db2fm -i db2inst1 -U
```

**Server: db2111-1, db2111-2**

Tell DB2 Fault Monitor to autostart instance

```
/opt/ibm/db2/V11.1/bin/db2iauto -on db2inst1
```

### Start, and configure the instance

**Server: db2111-1, db2111-2**

Become the instance user

```
su - db2inst1
```

**Server: db2111-1, db2111-2**

Configure administrative server to set the following

1.  Configure a DAS group
2.  Enable the internal schedular
3.  Configure a SMTP server for alerts
4.  Create a TOOLSDB database
5.  Configure administrative server to use TOOLSDB

```
db2 UPDATE ADMIN CFG USING DASADM_GROUP dasadm1
db2 UPDATE ADMIN CFG USING SCHED_ENABLE ON
db2 UPDATE ADMIN CFG USING SMTP_SERVER smtp
db2 CREATE TOOLS CATALOG SYSTOOLS CREATE NEW DATABASE TOOLSDB
db2 UPDATE ADMIN CFG USING TOOLSCAT_INST db2inst1 TOOLSCAT_DB TOOLSDB
```

Check that the administrative configuration is correct

```
db2 GET ADMIN CFG
```

**Server: db2111-1, db2111-2**

Do some additional configuration to the DB2 instance

```
db2set DB2_EVALUNCOMMITTED=YES
db2set DB2_INLIST_TO_NLJN=YES
db2 UPDATE DBM CFG USING query_heap_sz 32768
db2 UPDATE DBM CFG USING maxagents 500
db2 UPDATE DBM CFG USING sheapthres 0
```

Check that the DBM configuration is correct

```
db2 GET DBM CFG
```

**Server: db2111-1, db2111-2**

Restart instance

```
db2 FORCE APPLICATION ALL
db2stop
db2start
```

**Server: db2111-1, db2111-2**

Log out as instance owner

```
logout
```

## Create high availability environment

### Initial OS configuration, and pre-checks on both nodes

Make sure that the database servers, and their respective instances knows themselves, and their partner with the correct hostnames.

**Server: db2111-1, db2111-2**

Remove 172.0.0.2 reference from local hosts file

```
sed -i 's/^127\.0\.0\.2/#127.0.0.2/g' /etc/hosts
```

**Server: db2111-1, db2111-2**

Add the respective partners hostnames to the local hosts file

```
if [ $HOSTNAME == db2111-1 ]; then echo -e "172.16.226.27\tdb2111-2.example.com\tdb2111-2" >> /etc/hosts; else echo -e "172.16.226.26\tdb2111-1.example.com\tdb2111-1" >> /etc/hosts; fi
```

**Server: db2111-1, db2111-2**

Check that each instance knows itself as the correct host.

```
if ! grep "0 $HOSTNAME" ~db2inst1/sqllib/db2nodes.cfg > /dev/null 2>&1; then echo "0 $HOSTNAME 0" >> ~db2inst1/sqllib/db2nodes.cfg; fi
```

**Server: db2111-1, db2111-2**

Check that both nodes can reach each other

```
if [ $HOSTNAME == db2111-1 ]; then ping -c 4 db2111-2; else ping -c 4 db2111-1; fi
```

**Server: db2111-1, db2111-2**

Add a db2inst_HADR port to service to both servers

```
echo "DB2_db2inst1_hadrdb_hadr   55001/tcp" >> /etc/services
```

**Server: db2111-1, db2111-2**

Tell DB2 Fault Monitor not to autostart instance

```
/opt/ibm/db2/V11.1/bin/db2iauto -off db2inst1
```

**Server: db2111-1, db2111-2**

Disable DB2 fault monitor

```
/opt/ibm/db2/V11.1/bin/db2fmcu -d -p /opt/ibm/db2/V11.1/bin/db2fmcd
telinit q
```

### Setup DB2 High Availability Disaster Recovery (HADR)

**Server: db2111-1**

Create shared storage root folder

```
rm -fr /net/main/srv/shared/db2/
mkdir -p /net/main/srv/shared/db2/
chgrp db2iadm1 /net/main/srv/shared/db2/
chmod g+w /net/main/srv/shared/db2/
```

**Server: db2111-1**

Become the instance owner

```
su - db2inst1
```

**Server: db2111-1**

Create the HADRDB database

```
db2 CREATE DATABASE HADRDB
```

**Server: db2111-1**

Configure archive logging

```
mkdir -p /home/db2inst1/hadrdb/logarch
mkdir -p /home/db2inst1/hadrdb/failarch

db2 CONNECT TO HADRDB
db2 UPDATE DATABASE CONFIGURATION USING logarchmeth1 "DISK:/home/db2inst1/hadrdb/logarch" failarchpath "/home/db2inst1/hadrdb/failarch" LOGINDEXBUILD ON
db2 CONNECT RESET
db2 DEACTIVATE DATABASE HADRDB
```

**Server: db2111-1**

Create a backup of the database

```
rm -f /net/files/srv/backup/db2/HADRDB.0.db2inst1.*
db2 BACKUP DATABASE HADRDB TO /net/files/srv/backup/db2/ EXCLUDE LOGS WITHOUT PROMPTING
```

**Server: db2111-2**

Become the instance owner

```
su - db2inst1
```

**Server: db2111-2**

Restore database from backup

```
mkdir -p /home/db2inst1/hadrdb/logarch
mkdir -p /home/db2inst1/hadrdb/failarch
db2 RESTORE DATABASE HADRDB FROM "/net/files/srv/backup/db2/"
```

**Server: db2111-1, db2111-2**

Common HADR configuration for HADRDB on both instances

```
db2 UPDATE DB CFG FOR HADRDB USING HADR_LOCAL_SVC DB2_db2inst1_hadrdb_hadr
db2 UPDATE DB CFG FOR HADRDB USING HADR_PEER_WINDOW 300
db2 UPDATE DB CFG FOR HADRDB USING HADR_REMOTE_INST DB2INST1
db2 UPDATE DB CFG FOR HADRDB USING HADR_REMOTE_SVC DB2_db2inst1_hadrdb_hadr
db2 UPDATE DB CFG FOR HADRDB USING HADR_SYNCMODE NEARSYNC
db2 UPDATE DB CFG FOR HADRDB USING HADR_TIMEOUT 120
```

**Server: db2111-1**

Configure HADR for HADRDB on db2111-1 (the primary node)

```
db2 UPDATE DB CFG FOR HADRDB USING HADR_LOCAL_HOST db2111-1
db2 UPDATE DB CFG FOR HADRDB USING HADR_REMOTE_HOST db2111-2
```

**Server: db2111-2**

Configure HADR for HADRDB on db2111-2 (the standby node)

```
db2 UPDATE DB CFG FOR HADRDB USING HADR_LOCAL_HOST db2111-2
db2 UPDATE DB CFG FOR HADRDB USING HADR_REMOTE_HOST db2111-1
```

**Server: db2111-2**

First start the HADR manager on db2111-2 as standby

```
db2 DEACTIVATE DATABASE HADRDB
db2 START HADR ON DATABASE HADRDB AS STANDBY
```

**Server: db2111-1**

Then start the HADR manager on db2111-1 as primary

```
db2 DEACTIVATE DATABASE HADRDB
db2 START HADR ON DATABASE HADRDB AS PRIMARY
```

**Server: db2111-1, db2111-2**

Check the HADR status for each node

```
db2 GET DB CFG FOR HADRDB | grep HADR
```

The role for HADRDB on db2111-1 should be PRIMARY, and on db2111-2 it should be STANDBY.

### Configure automatic client rerouting

**Server: db2111-1**

Define db2111-2 as an alternate server on db2111-1

```
db2 UPDATE ALTERNATE SERVER FOR DATABASE HADRDB USING HOSTNAME db2111-2 PORT 50001
```

**Server: db2111-2**

Define db2111-1 as an alternate server on db2111-2

```
db2 UPDATE ALTERNATE SERVER FOR DATABASE HADRDB USING HOSTNAME db2111-1 PORT 50001
```

**Server: db2111-1**

Stop HADR on db2111-1

```
db2 STOP HADR ON DATABASE HADRDB
db2stop
```

**Server: db2111-2**

Restart HADR on db2111-2

```
db2 DEACTIVATE DATABASE HADRDB
db2 STOP HADR ON DATABASE HADRDB
db2stop
db2start
db2 DEACTIVATE DATABASE HADRDB
db2 START HADR ON DATABASE HADRDB AS STANDBY
```

**Server: db2111-1**

Start HADR on db2111-1

```
db2start
db2 DEACTIVATE DATABASE HADRDB
db2 START HADR ON DATABASE HADRDB AS PRIMARY
```

### Test failover

**Server: db2111-1**

Check the status on both db2111-1, and db2111-2

```
db2pd -hadr -db HADRDB
```

**Server: db2111-1**

Kill HADR on db2111-1

```
db2_kill
```

**Server: db2111-2**

Force standby database on db2111-2 to assume primary role

```
db2 TAKEOVER HADR ON DB HADRDB BY FORCE
```

**Server: db2111-2**

Check the status of HADR on db2111-2

```
db2pd -hadr -db HADRDB
```

**Server: db2111-1**

Start the database on db2111-1 in the standby role

```
db2 DEACTIVATE DATABASE HADRDB
db2 STOP HADR ON DATABASE HADRDB
db2stop
db2start
db2 DEACTIVATE DATABASE HADRDB
db2 START HADR ON DATABASE HADRDB AS STANDBY
```

**Server: db2111-1**

Check the status of HADR on db2111-1

```
db2pd -hadr -db HADRDB
```

Now test that you can switch the primary role back to db2111-1, and logout.

### Configure WebSphere Application Server to support client rerouting

You can tell clients that a database exists in a HADR configuration, and which servers/ports exists on.

**Server: WAS DMGR**

On WAS DMGR node use the following example script:

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/configureDataSourceClientReroute.py"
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

configureDataSourceClientReroute('/ServerCluster/PortalCluster/JDBCProvider/dbJDBC_db2/DataSource/hadrdbDS/', 'db1-1.example.com,db2111-2.example.com', '50001,50001', 30, 3 )

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/configureDataSourceClientReroute.py"
```

### Configure the Tivoli System Automation (TSA) cluster

HADR only handles log replication, to ensure that transactions performed on the primary node is also committed to the standby node. It does not include a virtual IP that can move between the two DB nodes, and relies on that the client through client reroute can figure out which node is the primary node. However if the primary node goes down, HADR will not automatically make the standby database the primary database - this requires the DBA to perform the TAKEOVER command, and consequently all DB2 clients experience ‘hiccups’ until they figure out that the primary is down, and that they have to switch to another the other DB2 node.

TSA solves this. TSA is included in the DB2 WSE package, and is very easy to configure, because its highly integrated into DB2 using the command db2haicu.

**NB: The problem with TSA is that you only associate one DB with one resource group, which means that each shared database needs its own IP address.**

**Server: db2111-1, db2111-2**

Define the node participants on both nodes

```
preprpnode db2111-1 db2111-2
```

**Server: db2111-1, db2111-2**

Become the instance owner

```
su - db2inst1
```

**Server: db2111-1, db2111-2**

Create a cluster definition in XML for db2haicu (on both nodes)

Syntax description for XML file, can be found here in the [IBM Knowledge Center for DB2](https://www.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.admin.ha.doc/doc/r0053130.html)

The quorum device is the IP address of the default gateway.

```
cat > /tmp/db2cluster-db2inst1.xml << EOF
<?xml version="1.0" encoding="UTF-8"?>
<DB2Cluster xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="db2ha.xsd" clusterManagerName="TSA" version="1.0">
  <ClusterDomain domainName="db2cluster-db2inst1">
    <Quorum quorumDeviceProtocol="network" quorumDeviceName="172.16.226.254" />
    <PhysicalNetwork physicalNetworkName="db2_public_network_0" physicalNetworkProtocol="ip">
      <Interface interfaceName="eth0" clusterNodeName="db2111-1">
        <IPAddress baseAddress="172.16.226.26" subnetMask="255.255.255.0" networkName="db2_public_network_0" />
      </Interface>
      <Interface interfaceName="eth0" clusterNodeName="db2111-2">
        <IPAddress baseAddress="172.16.226.27" subnetMask="255.255.255.0" networkName="db2_public_network_0" />
      </Interface>
    </PhysicalNetwork>
    <ClusterNode clusterNodeName="db2111-1" />
    <ClusterNode clusterNodeName="db2111-2" />
  </ClusterDomain>
  <FailoverPolicy>
    <HADRFailover />
  </FailoverPolicy>
  <DB2PartitionSet>
    <DB2Partition dbpartitionnum="0" instanceName="db2inst1" />
  </DB2PartitionSet>
  <HADRDBSet>
    <HADRDB databaseName="HADRDB" localInstance="db2inst1" remoteInstance="db2inst1" localHost="db2111-1" remoteHost="db2111-2" />
    <VirtualIPAddress baseAddress="172.16.226.28" subnetMask="255.255.255.0" networkName="db2_public_network_0" />
  </HADRDBSet>
</DB2Cluster>
EOF
```

**Server: db2111-2**

Create the cluster (run first on standby, and then on primary)

```
db2haicu -f /tmp/db2cluster-db2inst1.xml
```

**Server: db2111-1**

Create the cluster (run first on standby, and then on primary)

```
db2haicu -f /tmp/db2cluster-db2inst1.xml
```

**Server: db2111-1, db2111-2**

Define virtual IP as an alternate server on both databases

```
db2 UPDATE ALTERNATE SERVER FOR DATABASE HADRDB USING HOSTNAME 172.16.226.28 PORT 50001
```

**Server: db2111-1, db2111-2**

Display the cluster status

```
lssam -V
```

**Server: db2111-1, db2111-2**

List TSA domains

```
lsrpdomain
```

**Server: db2111-1, db2111-2**

List TSA nodes

```
lsrpnode
```

### TSA failover test

**db2111-1, db2111-2**

List your resource groups

```
lsrg
```

**db2111-1**

Stop primary node

```
shutdown
```

**db2111-2**

Use lssam to see which node is active

```
lssam
```

**db2111-2**

Take the RG on the primary node offline

```
chrg -o offline db2_db2inst1_db2111-1_0-rg
```

**db2111-2**

Now list your resources groups again to check that the active node is now db2111-2

```
lsrg
```

## Enable DB2 SSL communication

Two SSL personal certificates have been created prior.

1.  CN: db2111-1.example.com        SANs: DNS:db2111-1.example.com, DNS:db2111-1, DNS:db2.example.com
2.  CN: db2111-2.example.com        SANs: DNS:db2111-2.example.com, DNS:db2111-2, DNS:db2.example.com

So these certificates will both support HADR client rerouting, as well as having a virtual IP with the DNS db2.example.com move between the two DB2 servers.

### Configure SSL configuration on server instance

**Server: db2111-1, db2111-2**

Define service for SSL listening port

```
echo "db2c_db2inst1s  51001/tcp" >> /etc/services
```

**Server: db2111-1, db2111-2**

Become the instance owner

```
su - db2inst1
```

**Server: db2111-1, db2111-2**

Create keystore directory

```
mkdir ~/sqllib/ssl
```

**Server: db2111-1, db2111-2**

Create certificate management store (CMS) keystore using GSK with a stash file.

```
~/sqllib/gskit/bin/gsk8capicmd_64 \
 -keydb \
 -create \
 -db ~/sqllib/ssl/${HOSTNAME}.example.com.kdb \
 -pw passw0rd \
 -type cms \
 -stash
```

**Server: db2111-1, db2111-2**

Import signer CA certificate (import all in CA chain)

```
~/sqllib/gskit/bin/gsk8capicmd_64 \
 -cert \
 -add \
 -db ~/sqllib/ssl/${HOSTNAME}.example.com.kdb \
 -pw passw0rd \
 -type cms \
 -label example-ca \
 -file /net/main/srv/common-setup/ssl/cacert.pem \
 -format ascii \
 -trust enable
```

**Server: db2111-1, db2111-2**

Import personal certificate from distributed PKCS#12 keystore

```
~/sqllib/gskit/bin/gsk8capicmd_64 \
 -cert \
 -import \
 -db /net/main/srv/common-setup/ssl/${HOSTNAME}.example.com-cert.p12 \
 -target ~/sqllib/ssl/${HOSTNAME}.example.com.kdb \
 -pw passw0rd \
 -target_pw passw0rd \
 -type pkcs12 \
 -label $HOSTNAME.example.com \
 -target_type cms
```

**Server: db2111-1, db2111-2**

Set personal certificate as default for keystore

```
~/sqllib/gskit/bin/gsk8capicmd_64 \
 -cert \
 -setdefault \
 -db ~/sqllib/ssl/${HOSTNAME}.example.com.kdb \
 -label $HOSTNAME.example.com \
 -pw passw0rd \
 -type cms
```

**Server: db2111-1, db2111-2**

List certificates in CMS keystore

```
~/sqllib/gskit/bin/gsk8capicmd_64 \
 -cert \
 -list \
 -db ~/sqllib/ssl/${HOSTNAME}.example.com.kdb \
 -pw passw0rd
```

**Server: db2111-1, db2111-2**

NB When the personal certificate expires, it's updated with this command

```
~/sqllib/gskit/bin/gsk8capicmd_64 \
 -cert \
 -receive \
 -db ~/sqllib/ssl/${HOSTNAME}.example.com.kdb \
 -file "/net/main/srv/common-setup/ssl/$HOSTNAME.example.com-cert.pem" \
 -pw passw0rd \
 -type kdb \
 -format ascii \
 -default_cert yes
```

**Server: db2111-1, db2111-2**

Tell instance which keystore, label, listening port, and SSL version to use.

```
db2 UPDATE DBM CFG USING \
 SSL_SVR_KEYDB /home/db2inst1/sqllib/ssl/${HOSTNAME}.example.com.kdb
db2 UPDATE DBM CFG USING \
 SSL_SVR_STASH /home/db2inst1/sqllib/ssl/${HOSTNAME}.example.com.sth
db2 UPDATE DBM CFG USING SSL_SVR_LABEL $HOSTNAME.example.com
db2 UPDATE DBM CFG USING SSL_SVCENAME db2c_db2inst1s
db2 UPDATE DBM CFG USING SSL_VERSIONS TLSv12
```

**Server: db2111-1, db2111-2**

Tell instance that it should both support unencrypted, and encrypted traffic

```
db2set DB2COMM=SSL,TCPIP
```

**Server: db2111-1, db2111-2**

Restart DB2 instance

```
db2 FORCE APPLICATION ALL
db2stop FORCE
db2start
```

**Server: db2111-1, db2111-2**

Check that the instance is now listening on both the unencrypted, and encrypted port.

```
lsof -i | grep db2c

Which should show
db2sysc 97521 db2inst1 8u IPv4 23183148 0t0 TCP *:db2c_db2inst1 (LISTEN)
db2sysc 97521 db2inst1 9u IPv4 23183150 0t0 TCP *:db2c_db2inst1s (LISTEN)
```

### Configure WebSphere Application Server to support encrypted communication

**Server: WAS DMGR**

On WAS DMGR node use the following example script

```
cat << EOF | su - was -s /bin/sh -c "tee /tmp/configureDataSourceSSL.py"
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

def configureDataSourceSSL(dataSourceName, sslConnection, portNumber):
  print 'Configuring Client Rerouting for DataSource: ' + dataSourceName
  dataSourceId = AdminConfig.getid(dataSourceName)
  if len(dataSourceId) < 1: return
  propertySet = AdminConfig.showAttribute(dataSourceId, 'propertySet')
  modifyJ2eeResourceProperty(propertySet, 'sslConnection ', sslConnection)
  modifyJ2eeResourceProperty(propertySet, 'portNumber ', portNumber)

configureDataSourceSSL('/ServerCluster/PortalCluster/JDBCProvider/dbJDBC_db2/DataSource/hadrdbDS/', 'true', '51001' )

print '+++ saving configuration +++'
result = AdminConfig.save()
EOF
su - was -s /bin/sh -c "/opt/IBM/WebSphere/AppServer/profiles/Dmgr01/bin/wsadmin.sh -conntype SOAP -lang jython -username wasadmin -password passw0rd -f /tmp/configureDataSourceSSL.py"
```

## Enable DB2 Native Encryption for Data At Rest Encryption (DARE)

### Initial instance configuration, and create a new encrypted DB

**Server: db2111-1**

Become the instance owner

```
su - db2inst1
```

**Server: db2111-1**

Create PKCS#12 keystore using GSK with a stash file.

```
~/sqllib/gskit/bin/gsk8capicmd_64 \
 -keydb \
 -create \
 -db /home/db2inst1/sqllib/ssl/db2inst1.p12 \
 -type pkcs12 \
 -pw "passw0rd" \
 -stash
```

**Server: db2111-1**

Update DB2 instance to use keystore

```
db2 UPDATE DBM CONFIG \
 USING KEYSTORE_LOCATION /home/db2inst1/sqllib/ssl/db2inst1.p12 \
 KEYSTORE_TYPE PKCS12
```

**Server: db2111-1**

Restart the instance

```
db2 FORCE APPLICATION ALL
db2stop FORCE
db2start
```

If you didn't create a stash file, then you would always have to start with the following command

```
db2start open keystore using "passw0rd"
```

**Server: db2111-1**

Create a new encrypted database

```
db2 CREATE DATABASE TESTDB1 ENCRYPT
```

**Server: db2111-1**

Check that DB2 have added a "personal certificate" for the new database in the keystore

```
~/sqllib/gskit/bin/gsk8capicmd_64 -cert -list -db /home/db2inst1/sqllib/ssl/db2inst1.p12 -stashed
```

**Server: db2111-1**

Check that the database is configured to use the same key

```
db2 CONNECT TO TESTDB1
db2 "SELECT MASTER_KEY_LABEL FROM TABLE(SYSPROC.ADMIN_GET_ENCRYPTION_INFO()) WHERE OBJECT_NAME='TESTDB1' AND OBJECT_TYPE='DATABASE'"
db2 CONNECT RESET
```

### Encrypt an existing database

This is done by making a backup of the existing database, dropping it, and restoring it as a encrypted database.

**Server**

```
db2111-1
```

Create an unecrypted database

```
db2 CREATE DATABASE TESTDB2
```

**Server**

```
db2111-1
```

Stuff some data into it

```
cat > ~/testdb2_testdata.sql << EOF
CREATE SCHEMA TESTSCHEMA;
CREATE TABLE TESTSCHEMA.TESTTABLE
 (ID    INTEGER      NOT NULL,
  NAME  VARCHAR(24)  NOT NULL,
  SCORE INTEGER      NOT NULL,
  PRIMARY KEY (ID))
 IN DATABASE TESTDB2;
INSERT INTO TESTSCHEMA.TESTTABLE (ID, NAME, SCORE ) VALUES  ( 1, 'John Doe', 75 );
INSERT INTO TESTSCHEMA.TESTTABLE (ID, NAME, SCORE ) VALUES  ( 2, 'Jane Doe', 99 );
COMMIT;
EOF
db2 CONNECT TO TESTDB2
db2 -tvf ~/testdb2_testdata.sql
db2 "SELECT * FROM TESTSCHEMA.TESTTABLE"
db2 CONNECT RESET
```

**Server**

```
db2111-1
```

Make a offline backup the unecrypted database

```
rm -f /net/files/srv/backup/db2/TESTDB2.0.db2inst1.*

db2 CONNECT TO TESTDB2
db2 QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS
db2 CONNECT RESET

db2 DEACTIVATE DATABASE TESTDB2
db2 BACKUP DATABASE TESTDB2 TO "/net/files/srv/backup/db2" EXCLUDE LOGS WITHOUT PROMPTING

db2 CONNECT TO TESTDB2
db2 UNQUIESCE DATABASE
db2 CONNECT RESET
```

**Server**

```
db2111-1
```

Check that backup is in good health

```
db2ckbkp $(ls -1 /net/files/srv/backup/db2/TESTDB2.0.db2inst1* | tail -1)
```

**Server**

```
db2111-1
```

Drop the old unencrypted database

```
db2 DROP DB TESTDB2
```

**Server**

```
db2111-1
```

Restore the database as encrypted

```
db2 RESTORE DATABASE TESTDB2 FROM "/net/files/srv/backup/db2/" ENCRYPT
```

**Server**

```
db2111-1
```

Check that the database is encrypted

```
db2 GET DB CFG FOR TESTDB2 | grep "Encrypted database"
```

**Server**

```
db2111-1
```

Check which certificate that the database is using

```
db2 CONNECT TO TESTDB2
db2 "select MASTER_KEY_LABEL from TABLE(SYSPROC.ADMIN_GET_ENCRYPTION_INFO()) where OBJECT_NAME='TESTDB2' and OBJECT_TYPE='DATABASE'"
db2 CONNECT RESET
```

**Server**

```
db2111-1
```

And check that the key have been created in the keystore

```
~/sqllib/gskit/bin/gsk8capicmd_64 -cert -list -db /home/db2inst1/sqllib/ssl/db2inst1.p12 -type pkcs12 -stashed
```

**Server**

```
db2111-1
```

And let's just check the data is intact

```
db2 CONNECT TO TESTDB2
db2 "SELECT * FROM TESTSCHEMA.TESTTABLE"
db2 CONNECT RESET
```

### Encrypt an existing HADR database

#### Lets first create a new HADRDB

**Server: db2111-1, db2111-2**

Add a testdb3 HADR port to services

```
echo "DB2_db2inst1_testdb3_hadr   55002/tcp" >> /etc/services
```

**Server: db2111-1**

Become instance owner

```
su - db2inst1
```

**Server: db2111-1**

Create the DB

```
db2 CREATE DB TESTDB3
```

**Server: db2111-1**

And we'll just reuse the test data

```
cat > ~/testdb3_testdata.sql << EOF
CREATE SCHEMA TESTSCHEMA;
CREATE TABLE TESTSCHEMA.TESTTABLE
 (ID    INTEGER      NOT NULL,
  NAME  VARCHAR(24)  NOT NULL,
  SCORE INTEGER      NOT NULL,
  PRIMARY KEY (ID))
 IN DATABASE TESTDB3;
INSERT INTO TESTSCHEMA.TESTTABLE (ID, NAME, SCORE ) VALUES  ( 1, 'John Doe', 75 );
INSERT INTO TESTSCHEMA.TESTTABLE (ID, NAME, SCORE ) VALUES  ( 2, 'Jane Doe', 99 );
COMMIT;
EOF
db2 CONNECT TO TESTDB3
db2 -tvf ~/testdb3_testdata.sql
db2 "SELECT * FROM TESTSCHEMA.TESTTABLE"
db2 CONNECT RESET
```

**Server: db2111-1**

Configure archive logging

```
mkdir -p /home/db2inst1/testdb3/logarch
mkdir -p /home/db2inst1/testdb3/failarch

db2 CONNECT TO TESTDB3
db2 UPDATE DATABASE CONFIGURATION USING logarchmeth1 "DISK:/home/db2inst1/testdb3/logarch" failarchpath "/home/db2inst1/testdb3/failarch" LOGINDEXBUILD ON
db2 CONNECT RESET
```

**Server: db2111-1**

Now backup the database on the shared file system

```
rm -f /net/files/srv/backup/db2/TESTDB3.0.db2inst1.*
db2 DEACTIVATE DATABASE TESTDB3
db2 BACKUP DATABASE TESTDB3 TO "/net/files/srv/backup/db2" EXCLUDE LOGS WITHOUT PROMPTING
```

Leave the database deactivated

**Server: db2111-1**

Check DB health

```
db2ckbkp $(ls -1 /net/files/srv/backup/db2/TESTDB3.0.db2inst1* | tail -1)
```

**Server: db2111-2**

Become the instance owner

```
su - db2inst1
```

**Server: db2111-2**

Restore database from backup

```
mkdir -p /home/db2inst1/testdb3/logarch
mkdir -p /home/db2inst1/testdb3/failarch

db2 RESTORE DATABASE TESTDB3 FROM "/net/files/srv/backup/db2/"
```

**Server: db2111-1, db2111-2**

Common HADR configuration for TESTDB3 on both instances

```
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_LOCAL_SVC DB2_db2inst1_testdb3_hadr
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_PEER_WINDOW 300
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_REMOTE_INST DB2INST1
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_REMOTE_SVC DB2_db2inst1_testdb3_hadr
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_SYNCMODE NEARSYNC
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_TIMEOUT 120
```

**Server: db2111-1**

Configure HADR for TESTDB3 on db2111-1 (the primary node)

```
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_LOCAL_HOST db2111-1
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_REMOTE_HOST db2111-2
```

**Server: db2111-2**

Configure HADR for TESTDB3 on db2111-2 (the standby node)

```
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_LOCAL_HOST db2111-2
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_REMOTE_HOST db2111-1
```

**Server: db2111-2**

First start the HADR manager on db2111-2 as standby

```
db2 DEACTIVATE DATABASE TESTDB3
db2 START HADR ON DATABASE TESTDB3 AS STANDBY
```

**Server: db2111-1**

Then start the HADR manager on db2111-1 as primary

```
db2 DEACTIVATE DATABASE TESTDB3
db2 START HADR ON DATABASE TESTDB3 AS PRIMARY
```

**Server: db2111-1, db2111-2**

Check the HADR status for each node

```
db2pd -db testdb3 -hadr
```

Verify that HADR is in Peer state, and that the HADR role for TESTDB3 on db2111-1 should be PRIMARY, and on db2111-2 it should be STANDBY.

**Server: db2111-1**

Define db2111-2 as an alternate server on db2111-1

```
db2 UPDATE ALTERNATE SERVER FOR DATABASE TESTDB3 USING HOSTNAME db2111-2 PORT 50001
```

**Server: db2111-2**

Define db2111-1 as an alternate server on db2111-2

```
db2 UPDATE ALTERNATE SERVER FOR DATABASE TESTDB3 USING HOSTNAME db2111-1 PORT 50001
```

**Server: db2111-1**

Stop HADR on db2111-1

```
db2 STOP HADR ON DATABASE TESTDB3
db2stop
```

**Server: db2111-2**

Restart HADR on db2111-2

```
db2 DEACTIVATE DATABASE TESTDB3
db2 STOP HADR ON DATABASE TESTDB3
db2stop
db2start
db2 DEACTIVATE DATABASE TESTDB3
db2 START HADR ON DATABASE TESTDB3 AS STANDBY
```

**Server: db2111-1**

Start HADR on db2111-1

```
db2start
db2 DEACTIVATE DATABASE TESTDB3
db2 START HADR ON DATABASE TESTDB3 AS PRIMARY
```

#### Great! Now lets encrypt the database

I won't go through how to configure the instance to support encryption. Please refer to the top chapter for how to.

**NB: Also don't let any applications use the database while this is done!**

**Server: db2111-1, db2111-2**

Disable directory caching

```
db2 UPDATE DBM CONFIG USING DIR_CACHE NO
```

**Server: db2111-1**

Stop HADR on db2111-1

```
db2 STOP HADR ON DATABASE TESTDB3
db2 FORCE APPLICATION ALL
db2stop force
db2start
```

**Server: db2111-2**

Stop HADR on db2111-2

```
db2 DEACTIVATE DATABASE TESTDB3
db2 STOP HADR ON DATABASE TESTDB3
db2 FORCE APPLICATION ALL
db2stop force
db2start
```

**Server: db2111-1**

Make a offline backup the unecrypted database

```
rm -f /net/files/srv/backup/db2/TESTDB3.0.db2inst1.*

db2 CONNECT TO TESTDB3
db2 QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS
db2 CONNECT RESET

db2 DEACTIVATE DATABASE TESTDB3
db2 BACKUP DATABASE TESTDB3 TO "/net/files/srv/backup/db2" EXCLUDE LOGS WITHOUT PROMPTING

db2 CONNECT TO TESTDB3
db2 UNQUIESCE DATABASE
db2 CONNECT RESET
```

**Server: db2111-1**

Check that backup is in good health

```
db2ckbkp $(ls -1 /net/files/srv/backup/db2/TESTDB3.0.db2inst1* | tail -1)
```

**Server: db2111-1**

Drop the old unencrypted database

```
db2 DEACTIVATE DB TESTDB3 
db2 DROP DB TESTDB3
rm -fr /home/db2inst1/testdb3/logarch
rm -fr /home/db2inst1/testdb3/failarch
```

**Server: db2111-1**

Restore the database as encrypted

```
mkdir -p /home/db2inst1/testdb3/logarch
mkdir -p /home/db2inst1/testdb3/failarch

db2 RESTORE DATABASE TESTDB3 FROM "/net/files/srv/backup/db2/" ENCRYPT
```

And roll forward logs (althought there shouldn't be any logs to roll forward, you still have to)

```
db2 ROLLFORWARD DB TESTDB3 TO END OF LOGS AND COMPLETE 
```

**Server: db2111-1**

Check that the database is encrypted

```
db2 GET DB CFG FOR TESTDB3 | grep "Encrypted database"
```

Check which certificate that the database is using

```
db2 CONNECT TO TESTDB3
db2 "select MASTER_KEY_LABEL from TABLE(SYSPROC.ADMIN_GET_ENCRYPTION_INFO()) where OBJECT_NAME='TESTDB3' and OBJECT_TYPE='DATABASE'"
db2 CONNECT RESET
```

And check that the key have been created in the keystore

```
~/sqllib/gskit/bin/gsk8capicmd_64 -cert -list -db /home/db2inst1/sqllib/ssl/db2inst1.p12 -type pkcs12 -stashed
```

**Server: db2111-1**

Check that the database is a STANDARD HADR role

```
db2 GET DB CFG FOR TESTDB3 | grep HADR
```

**Server: db2111-1**

Now we need to get the personal certificate key label into a file for reuse

```
db2 CONNECT TO TESTDB3
db2 "SELECT MASTER_KEY_LABEL FROM TABLE(SYSPROC.ADMIN_GET_ENCRYPTION_INFO()) WHERE OBJECT_NAME='TESTDB3' AND OBJECT_TYPE='DATABASE'" | grep TESTDB3 | sed 's/\s.*$//' > /net/files/srv/backup/db2/TESTDB3.keylabel
db2 CONNECT RESET
```

Export personal certificate into a keystore on the shared filesystem

```
~/sqllib/gskit/bin/gsk8capicmd_64 -cert -export -db /home/db2inst1/sqllib/ssl/db2inst1.p12 -stashed -label $(cat /net/files/srv/backup/db2/TESTDB3.keylabel) -target /net/files/srv/backup/db2/TESTDB3.p12 -target_type pkcs12 -target_pw "passw0rd"
```

Check that the personal certificate was imported into the keystore on the shared file system

```
~/sqllib/gskit/bin/gsk8capicmd_64 -cert -list -db /net/files/srv/backup/db2/TESTDB3.p12 -type pkcs12 -pw passw0rd
```

**Server: db2111-1**

And now we make a backup of the encrypted database

```
rm -f /net/files/srv/backup/db2/TESTDB3.0.db2inst1.*

db2 CONNECT TO TESTDB3
db2 QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS
db2 CONNECT RESET

db2 DEACTIVATE DATABASE TESTDB3
db2 BACKUP DATABASE TESTDB3 ONLINE TO "/net/files/srv/backup/db2" INCLUDE LOGS WITHOUT PROMPTING

db2 CONNECT TO TESTDB3
db2 UNQUIESCE DATABASE
db2 CONNECT RESET
```

**Server: db2111-2**

Import the TESTDB3 personal certificate into an existing keystore on db2111-2

```
~/sqllib/gskit/bin/gsk8capicmd_64 -cert -import -db /net/files/srv/backup/db2/TESTDB3.p12 -pw passw0rd -label $(cat /net/files/srv/backup/db2/TESTDB3.keylabel) -target /home/db2inst1/sqllib/ssl/db2inst1.p12 -target_type pkcs12 -target_stashed
```

And check that the key have been imported in the keystore

```
~/sqllib/gskit/bin/gsk8capicmd_64 -cert -list -db /home/db2inst1/sqllib/ssl/db2inst1.p12 -type pkcs12 -stashed
```

**Server: db2111-2**

```
db2 DEACTIVATE DB TESTDB3
db2 DROP DB TESTDB3
rm -fr /home/db2inst1/testdb3/logarch
rm -fr /home/db2inst1/testdb3/failarch
```

**Server: db2111-2**

Check that the backup uses the correct certificate

```
db2 "RESTORE DATABASE TESTDB3 FROM "/net/files/srv/backup/db2/" ENCROPTS 'SHOW MASTER KEY DETAILS' ENCRYPT"
cat ~/sqllib/db2dump/TESTDB3.0.db2inst1.DBPART000.*.masterKeyDetails | grep Label
```

**Server: db2111-2**

Restore the database

```
mkdir -p /home/db2inst1/testdb3/logarch
mkdir -p /home/db2inst1/testdb3/failarch
db2 RESTORE DATABASE TESTDB3 FROM "/net/files/srv/backup/db2/" ENCRYPT MASTER KEY LABEL $(cat /net/files/srv/backup/db2/TESTDB3.keylabel)
```

And roll forward logs (althought there shouldn't be any logs to roll forward, you still have to)

```
db2 ROLLFORWARD DB TESTDB3 TO END OF LOGS AND COMPLETE
```

**Server: db2111-2**

Check that the database is encrypted

```
db2 GET DB CFG FOR TESTDB3 | grep "Encrypted database"
```

**Server: db2111-2**

Common HADR configuration for TESTDB3 on both instances

```
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_LOCAL_SVC DB2_db2inst1_testdb3_hadr
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_PEER_WINDOW 300
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_REMOTE_INST DB2INST1
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_REMOTE_SVC DB2_db2inst1_testdb3_hadr
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_SYNCMODE NEARSYNC
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_TIMEOUT 120
```

**Server: db2111-1**

Configure HADR for TESTDB3 on db2111-1 (the primary node)

```
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_LOCAL_HOST db2111-1
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_REMOTE_HOST db2111-2
```

**Server: db2111-2**

Configure HADR for TESTDB3 on db2111-2 (the standby node)

```
db2 UPDATE DB CFG FOR TESTDB3 USING HADR_LOCAL_HOST db2111-2db2 UPDATE DB CFG FOR TESTDB3 USING HADR_REMOTE_HOST db2111-1
```

**Server: db2111-2**

First start the HADR manager on db2111-2 as standby

```
db2 DEACTIVATE DATABASE TESTDB3
db2 START HADR ON DATABASE TESTDB3 AS STANDBY
```

**Server: db2111-1**

Then start the HADR manager on db2111-1 as primary

```
db2 DEACTIVATE DATABASE TESTDB3
db2 START HADR ON DATABASE TESTDB3 AS PRIMARY
```

**Server: db2111-1, db2111-2**

Check the HADR status for each node

```
db2pd -db testdb3 -hadr
```

Verify that HADR is in Peer state, and that the HADR role for TESTDB3 on db2111-1 should be PRIMARY, and on db2111-2 it should be STANDBY.

**Server: db2111-1**

Define db2111-2 as an alternate server on db2111-1

```
db2 UPDATE ALTERNATE SERVER FOR DATABASE TESTDB3 USING HOSTNAME db2111-2 PORT 50001
```

**Server: db2111-2**

Define db2111-1 as an alternate server on db2111-2

```
db2 UPDATE ALTERNATE SERVER FOR DATABASE TESTDB3 USING HOSTNAME db2111-1 PORT 50001
```

**Server: db2111-1**

Stop HADR on db2111-1

```
db2 STOP HADR ON DATABASE TESTDB3
db2stop
```

**Server: db2111-2**

Restart HADR on db2111-2

```
db2 DEACTIVATE DATABASE TESTDB3
db2 STOP HADR ON DATABASE TESTDB3
db2stop
db2start
db2 DEACTIVATE DATABASE TESTDB3
db2 START HADR ON DATABASE TESTDB3 AS STANDBY
```

**Server: db2111-1**

Start HADR on db2111-1

```
db2start
db2 DEACTIVATE DATABASE TESTDB3
db2 START HADR ON DATABASE TESTDB3 AS PRIMARY
```

## Some helpful commands

**Server: db2111-1, db2111-2**

Check status if TSA cluster

```
lssam -V
```

**Server: db2111-1, db2111-2**

Returns the status of the fault monitor daemon

```
/opt/ibm/db2/V11.1/bin/db2fm -i db2inst1 -S
```

**Server: db2111-1, db2111-2**

Check that the administrative configuration

```
db2 GET ADMIN CFG
```

**Server: db2111-1, db2111-2**

Check that the instance configuration

```
db2 GET DBM CFG
```

**Server: db2111-1, db2111-2**

Check that the HADRDB configuration

```
db2 GET DB CFG FOR HADRDB
```

**Server: db2111-1, db2111-2**

Check that the HADRDB HADR status

```
db2pd -hadr -db HADRDB
```

## Some helpful scripts

This is a small collection of my own maintenance scripts

### Scripts for daily maintenance

**Server: db2111-1, db2111-2**

Offline backup of all databases in instance

```
cat > /usr/local/bin/db2_offline_backup_all.sh << EOF
#!/bin/sh
BACKUP_DIR=/net/files/srv/backup/db2

if [ ! -d \$BACKUP_DIR/\$HOST/\$DB2INSTANCE ]; then
  mkdir -p \$BACKUP_DIR/\$HOST/\$DB2INSTANCE || exit 1
fi

for db in \`db2 LIST DATABASE DIRECTORY | grep "Database name" | awk '{print \$4}'\`; do
  TIMESTAMP=\$(date +%Y%m%d%H%M%S)
  echo "********** starting offline backup of \$db at \$TIMESTAMP**********"
  db2 CONNECT TO \$db
  db2 QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS
  db2 CONNECT RESET
  db2 DEACTIVATE DATABASE \$db
  db2 BACKUP DATABASE \$db TO "\$BACKUP_DIR/\$HOST/\$DB2INSTANCE" EXCLUDE LOGS WITHOUT PROMPTING
  db2 CONNECT TO \$db
  db2 UNQUIESCE DATABASE
  db2 CONNECT RESET
  echo "********** check backup of \$db **********"
  db2ckbkp \$(ls -1 \$BACKUP_DIR/\$HOST/\$DB2INSTANCE/\${db}* | tail -1) || exit 1
  echo "********** prune history before \$TIMESTAMP **********"
  db2 CONNECT TO \$db
  db2 PRUNE HISTORY \$TIMESTAMP AND DELETE
  db2 CONNECT RESET
done
EOF
chgrp db2iadm1 /usr/local/bin/db2_offline_backup_all.sh
chmod 0750 /usr/local/bin/db2_offline_backup_all.sh
```

**Server: db2111-1, db2111-2**

Online backup of all databases in instance

```
cat > /usr/local/bin/db2_online_backup_all.sh << EOF
#!/bin/sh
BACKUP_DIR=/net/files/srv/backup/db2

if [ ! -d \$BACKUP_DIR/\$HOST/\$DB2INSTANCE ]; then
  mkdir -p \$BACKUP_DIR/\$HOST/\$DB2INSTANCE || exit 1
fi

for db in \`db2 LIST DATABASE DIRECTORY | grep "Database name" | awk '{print \$4}'\`; do
  TIMESTAMP=\$(date +%Y%m%d%H%M%S)
  echo "********** starting online backup of \$db at \$TIMESTAMP**********"
  db2 BACKUP DATABASE \$db ONLINE TO "\$BACKUP_DIR/\$HOST/\$DB2INSTANCE" INCLUDE LOGS WITHOUT PROMPTING
  echo "********** check backup of \$db **********"
  db2ckbkp \$(ls -1 \$BACKUP_DIR/\$HOST/\$DB2INSTANCE/\${db}* | tail -1) || exit 1
  echo "********** prune history before \$TIMESTAMP **********"
  db2 CONNECT TO \$db
  db2 PRUNE HISTORY \$TIMESTAMP AND DELETE
  db2 CONNECT RESET
done
EOF
chgrp db2iadm1 /usr/local/bin/db2_online_backup_all.sh
chmod 0750 /usr/local/bin/db2_online_backup_all.sh
```

**Server: db2111-1, db2111-2**

Reorg all databases in instance

```
cat > /usr/local/bin/db2_reorg_all.sh << EOF
#!/bin/sh
for db in \`db2 LIST DATABASE DIRECTORY | grep "Database name" | awk '{print \$4}'\`; do
    echo "********** checking \$db **********"
    db2 CONNECT TO \$db
    db2 REORGCHK UPDATE STATISTICS ON TABLE ALL  | grep -B1 \* | grep 'Table:' | awk '{print \$2}' > /tmp/tables
    for table in \`cat /tmp/tables\`; do
        echo "********** running reorg on \$table **********"
        db2 REORG TABLE \$table ALLOW NO ACCESS
        db2 REORG INDEXES ALL FOR TABLE \$table ALLOW NO ACCESS
        db2 RUNSTATS ON TABLE \$table AND INDEXES ALL
    done
    db2 TERMINATE
    rm /tmp/tables
done
EOF
chgrp db2iadm1 /usr/local/bin/db2_reorg_all.sh
chmod 0750 /usr/local/bin/db2_reorg_all.sh
```

### Scripts for fixpack post installation steps

**Server: db2111-1, db2111-2**

Update all databases in instance

```
cat > /usr/local/bin/db2_update_all.sh << EOF
#!/bin/sh
for db in \`db2 LIST DATABASE DIRECTORY | grep "Database name" | awk '{print \$4}'\`; do
    echo "********** updating \$db **********"
    db2updv10 -d \$db
done
EOF
chgrp db2iadm1 /usr/local/bin/db2_update_all.sh
chmod 0750 /usr/local/bin/db2_update_all.sh
```

**Server: db2111-1, db2111-2**

Rebind all databases

```
cat > /usr/local/bin/db2_rebind_all.sh << EOF
#!/bin/sh
for db in \`db2 LIST DATABASE DIRECTORY | grep "Database name" | awk '{print \$4}'\`; do
    echo "********** rebinding \$db **********"
    db2 CONNECT TO \$db
    db2 BIND \$HOME/sqllib/bnd/db2schema.bnd BLOCKING ALL GRANT PUBLIC SQLERROR CONTINUE
    db2 BIND \$HOME/sqllib/bnd/@db2ubind.lst BLOCKING ALL GRANT PUBLIC ACTION ADD
    db2 BIND \$HOME/sqllib/bnd/@db2cli.lst BLOCKING ALL GRANT PUBLIC ACTION ADD
    db2 TERMINATE
    db2rbind \$db -l \${db}.rbind_out all
done
EOF
chgrp db2iadm1 /usr/local/bin/db2_rebind_all.sh
chmod 0750 /usr/local/bin/db2_rebind_all.sh
```

### Create SysV start-up scripts

**Server: db2111-1, db2111-2**

DAS instance

```
cat > /etc/init.d/dasusr1 << EOF
#!/bin/sh
# Copyright (c) 2007 IBM Corp.
#
# Author: Valdemar Lemche <valdemar@lemche.net>
#
# /etc/init.d/dasusr1
#
### BEGIN INIT INFO
# Provides:          dasusr1
# Required-Start:    \$network
# Required-Stop:
# Default-Start:     3 5
# Default-Stop:      0 1 2 4 6
# Description: db2admin - Starts the DB2 administrative instance
### END INIT INFO

PATH=/sbin:/bin:/usr/sbin:/usr/bin:/usr/local/sbin:/usr/local/bin
RUNDIR=/var/run
DASUSR=dasusr1

case "\$1" in
    start)
        echo -n "Starting DB2 administrative instance, \$DASUSR: db2admin"
        su -l \$DASUSR -c "db2admin start" >> /var/log/rc\$DASUSR.log 2>&1
        su -l \$DASUSR -c "dasauto -on" >> /var/log/rc\$DASUSR.log 2>&1
        echo .
        ;;
    stop)
        echo -n "Stopping DB2 administrative instance, \$DASUSR: db2admin"
        su -l \$DASUSR -c "dasauto -off" >> /var/log/rc\$DASUSR.log 2>&1
        su -l \$DASUSR -c "db2admin stop"  >> /var/log/rc\$DASUSR.log 2>&1
        echo .
        ;;
    restart)
        \$0 stop
        \$0 start
        ;;
    *)
        echo "Usage: \$0 {start|stop|restart}" >&2
        exit 1
        ;;
esac
exit 0
EOF
```

**Server: db2111-1, db2111-2**

DB2 instance

```
cat > /etc/init.d/db2inst1 << EOF
#!/bin/sh
# Copyright (c) 2007 IBM Corp.
#
# Author: Valdemar Lemche <valdemar@lemche.net>
#
# /etc/init.d/db2inst1
#
### BEGIN INIT INFO
# Provides:          db2inst1
# Required-Start:    \$network
# Required-Stop:
# Default-Start:     3 5
# Default-Stop:      0 1 2 4 6
# Description: db2start - Starts the DB2 instance db2inst1
### END INIT INFO

PATH=/sbin:/bin:/usr/sbin:/usr/bin:/usr/local/sbin:/usr/local/bin
RUNDIR=/var/run
DB2INST=db2inst1

case "\$1" in
    start)
        echo -n "Starting DB2 instance, \$DB2INST: db2start"
        su - \$DB2INST -c db2start  >> /var/log/rc\$DB2INST.log 2>&1
        echo .
        ;;
    stop)
        echo -n "Stopping DB2 instance, \$DB2INST: db2stop"
        su - \$DB2INST -c "db2 force application all" >> /var/log/rc\$DB2INST.log 2>&1
        su - \$DB2INST -c db2stop >> /var/log/rc\$DB2INST.log 2>&1
        echo .
        ;;
    restart)
        \$0 stop
        \$0 start
        ;;
    *)
        echo "Usage: \$0 {start|stop|restart}" >&2
        exit 1
        ;;
esac
exit 0
EOF
```

**Server: db2111-1, db2111-2**

Make the scripts executable

```
chmod +x /etc/init.d/dasusr1
chmod +x /etc/init.d/db2inst1
```

**Server: db2111-1, db2111-2**

The DB2 services are started automatically by the DB2 Fault Monitor, or by TSA, but if you would rather start them using a SysV script then run the command below. (Although if you use TSA, then that would really mess up your cluster)

```
chkconfig dasusr1 on
chkconfig db2inst1 on
```

## DB2 clients

### Install DB2 client product

**Server: db2-client**

Install DB2 Runtime Client 10.5 GA (10.5.0.0)

```
/net/files/srv/install/db2WSE/10503/linux64/WSE/db2_install -b /opt/ibm/db2/V11.1 -p RTCL -n
```

**Server: db2-client**

Install DB2 10.5 universal fixpack 3 (10.5.0.5)

```
/net/files/srv/install/db2fps/10505/linux64/universal/installFixPack -b /opt/ibm/db2/V11.1 -n
```

**Server: db2-client**

#### Create a client instance for type 2 connections

Create the DB2 common instance group

```
groupadd db2iadm1
```

Create the instance user

```
useradd -m -g db2iadm1 -G db2iadm1 db2inst1
passwd db2inst1 # use "passw0rd"
```

Create the client instance

```
/opt/ibm/db2/V11.1/instance/db2icrt -a SERVER -s CLIENT db2inst1
```

Connect your instance to a database on a remote DB2 server

**Server: db2-client**

Become the instance user

```
su - db2inst1
```

**Server: db2-client**

Import the DB2 variables (PATH, instance name etc)

```
. ~/sqllib/db2profile
```

**Server: db2-client**

Catalog the remote DB2 server

```
db2 CATALOG TCPIP NODE DB2 REMOTE db2111-1.example.com SERVER 50001
db2 TERMINATE
```

**Server: db2-client**

Catalog a database on the remote server

```
db2 CATALOG DATABASE HADRDB AS HADRDB AT NODE DB2
db2 TERMINATE
```

**Server: db2-client**

Test that you can connect to the remote database

```
db2 CONNECT TO HADRDB USER db2inst1 USING passw0rd
db2 TERMINATE
```

**Server: db2-client**

List cataloged nodes

```
db2 LIST NODE DIRECTORY
```

**Server: db2-client**

List cataloged databases

```
db2 LIST DATABASE DIRECTORY
```

**Server: db2-client**

Removing cataloged databases, and servers

```
db2 UNCATALOG DATABASE HADRDB
db2 UNCATALOG NODE DB2
db2 TERMINATE
```

### Installing Data Studio components

#### Installing Installation Manager

Download and install the latest from [Installation Manager and Packaging Utility download documents](http://www-01.ibm.com/support/docview.wss?uid=swg27025142)

**Server: db2-client**

Install Installation Manager 1.8.5.0

```
/net/files/srv/install/im/1850/linux64/tools/imcl\
 install com.ibm.cic.agent\
 -acceptLicense\
 -accessRights group\
 -eclipseLocation /opt/IBM/InstallationManager\
 -installationDirectory /opt/IBM/InstallationManager\
 -dataLocation /opt/IBM/IMDataLocation\
 -log /tmp/install-im-log.xml\
 -nl en\
 -record /tmp/install-im-response.xml\
 -repositories /net/files/srv/install/im/1850/linux64\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.preserveDownloadedArtifacts=false,\
offering.service.repositories.areUsed=false,\
com.ibm.cic.common.core.preferences.searchForUpdates=false\
 -showVerboseProgress
```

**Server: db2-client**

Add imcl to PATH

```
cat > /etc/profile.d/imcl_path.sh << EOF
#!/bin/sh
test \$UID -lt 100 && PATH=\${PATH}:/opt/IBM/InstallationManager/eclipse/tools
export PATH
EOF
. /etc/profile.d/imcl_path.sh
```

**Server: db2-client**

Add imcl bash completion

```
wget -O /etc/bash_completion.d/imcl "https://raw.githubusercontent.com/atterdag/bash-completion-imcl/master/imcl"
. /etc/bash_completion.d/imcl
```

#### Install DS Client 4.1.2.0

A list of DS image list can be found in this [Download and install IBM Data Studio Version 4.1.x](http://www-01.ibm.com/support/docview.wss?uid=swg24037681#Linux_tab).

**Server: db2-client**

```
imcl install com.ibm.datastudio.int.e42,com.ibm.ids.core,com.ibm.app.dev,com.ibm.db.admin,tune,com.ibm.db.runsql\
 -acceptLicense\
 -eclipseLocation /opt/IBM/DS4.1.2\
 -installationDirectory /opt/IBM/DS4.1.2\
 -installFixes none\
 -log /tmp/install-dsclnt4120-log.xml\
 -nl en\
 -record /tmp/install-dsclnt4120-response.xml\
 -repositories /net/files/srv/install/dsclnt/4120\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.prWSErveDownloadedArtifacts=false\
 -properties user.help.option=remote\
 -showVerboseProgress
```

**Server: db2-client**

After you install it, then you run by calling

```
/opt/IBM/DS4.1.2/eclipse 
```

And the configuration is pretty self explanatory.

#### Install DS Web Console 4.1.1.0

**Server: db2-client**

First create a response file

```
cat > /tmp/install-dswc4110.rsp << EOF
#
# Installation parameters
#
IBM_IM.INSTALL_DIR = //opt//IBM//InstallationManager//eclipse
IBM_IM.SHARED_DIR = //opt//IBM//IBMIMShared
PRODUCT.INSTALL_DIR = //opt//IBM//DSWC4.1.1

#
# Configuration parameters
#
WEB_CONSOLE.USER_NAME = admin
WEB_CONSOLE.USER_PASSWORD = passw0rd
WEB_CONSOLE.ENABLE_HTTP = TRUE
WEB_CONSOLE.HTTP_PORT = 11086
WEB_CONSOLE.ENABLE_HTTPS = FALSE
WEB_CONSOLE.HTTPS_PORT = 11087
WEB_CONSOLE.CONTROL_PORT = 11088
WEB_CONSOLE.STOP_SERVER = TRUE
EOF

 -properties user.help.option=remote\
 -showVerboseProgress
```

**Server: db2-client**

Then install using a IM wrapper script

```
/net/files/srv/install/dswc/4110/install_DSWC \
-silent \
-acceptLicense \
-log /tmp/install-dswc4110.log \
-input /tmp/install-dswc4110.rsp
```

Or you can just run imcl directly

```
imcl install com.ibm.com.ibm.datastudio.dswc.offering\
 -acceptLicense\
 -eclipseLocation /opt/IBM/DSWC4.1.1\
 -installationDirectory /opt/IBM/DSWC4.1.1\
 -installFixes none\
 -log /tmp/install-dswc4110-log.xml\
 -nl en\
 -record /tmp/install-dswc4110-response.xml\
 -repositories /net/files/srv/install/dswc/4110\
 -sharedResourcesDirectory /opt/IBM/IMShared\
 -preferences com.ibm.cic.common.core.preferences.keepFetchedFiles=false,\
com.ibm.cic.common.core.preferences.prWSErveDownloadedArtifacts=false\
```

**Server:**

Start with configuring DSWC with …

```
/opt/IBM/DSWC4.1.1/bin/config_DSWC -silent -input /tmp/install-dswc4110.rsp
```

And you access the console on http://db2111-1.example.com:11086

**Server:**

You control DSWC with

```
/opt/IBM/DSWC4.1.1/bin/start.sh
/opt/IBM/DSWC4.1.1/bin/stop.sh
/opt/IBM/DSWC4.1.1/bin/status.sh
```

# Updating DB2

## Installing a DB2 fixpack

### For standalone servers

**Server: db2111-1**

Stopping, and disable start up of all instances

```
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  su -l $dbinst -c "db2 DEACTIVATE DATABASE HADRDB; db2 STOP HADR ON DATABASE HADRDB; db2 force applications all; db2 terminate; db2stop; db2licd -end"
  /opt/ibm/db2/V11.1/bin/db2iauto -off $dbinst
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -K
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -k
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -f off
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -a off
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -T 100/200
done
```

**Server: db2111-1**

Disable DB2 Administration Server

```
su -l dasusr1 -c "dasauto -off"
su -l dasusr1 -c "db2admin stop"
```

**Server: db2111-1**

Disable DB2 Fault Monitor

```
/opt/ibm/db2/V11.1/bin/db2fmcu -d 
telinit q
```

**Server: db2111-1**

Clean memory for any DB2 related libraries

```
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  su -l $dbinst -c "ipclean"
done
```

**Server: db2111-1**

Check that no DB2 libraries are in memory

```
lsof +D /opt/ibm/db2/V11.1
```

**Server: db2111-1**

Installing universal fixpack

```
/net/files/srv/install/db2fps/10507/linux64/universal/installFixPack -b /opt/ibm/db2/V11.1 -n
```

**Server: db2111-1**

Update instances

```
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  /opt/ibm/db2/V11.1/instance/db2iupdt $dbinst
done
```

**Server: db2111-1**

Update DB2 Administration Server instance

```
/opt/ibm/db2/V11.1/instance/dasupdt
```

**Server: db2111-1**

Update and rebind all databases in all instances

```
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  su -l $dbinst -c "db2start"
  su -l $dbinst -c "/usr/local/bin/db2_offline_backup_all.sh"
  su -l $dbinst -c "/usr/local/bin/db2_update_all.sh"
  su -l $dbinst -c "/usr/local/bin/db2_rebind_all.sh"
done
```

**Server: db2111-1**

Enable DB2 Fault Monitor

```
/opt/ibm/db2/V11.1/bin/db2fmcu -u -p /opt/ibm/db2/V11.1/bin/db2fmcd
telinit q
```

**Server: db2111-1**

Enable DB2 Administration Server

```
su -l dasusr1 -c "dasauto -on"
su -l dasusr1 -c "db2admin start"
```

**Server: db2111-1**

Enable DB2 Fault Monitor, and automatic start of all instances

```
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -f on
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -a on
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -T 100/200
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -U
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -S
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -u
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -s
  /opt/ibm/db2/V11.1/bin/db2iauto -on $dbinst
done
```

### For clustered servers with TSA

```
Ref http://www.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.admin.ha.doc/doc/t0011766.html
```

**Item**

```
Server
```

```
Task
```

**Item**

```
db2111-2
```

```
Take resource group offline on the standby node
chrg -o offline db2_db2inst1_db2111-2_0-rg
```

**Item**

```
db2111-2
```

```
Check that its offline
lssam -g db2_db2inst1_db2111-2_0-rg
```

**Item**

```
db2111-2
```

```
Stop node
stoprpnode db2111-2
```

**Item**

```
db2111-2
```

```
Disable DB2 Administration Server
su -l dasusr1 -c "dasauto -off"
su -l dasusr1 -c "db2admin stop"
```

**Item**

```
db2111-2
```

```
Clean memory for any DB2 related libraries
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  su -l $dbinst -c "ipclean"
done
```

**Item**

```
db2111-2
```

```
Check that no DB2 libraries are in memory
lsof +D /opt/ibm/db2/V11.1
```

```
Installing universal fixpack on standby node
/net/files/srv/install/db2fps/1014/linux64/universal/installFixPack -b /opt/ibm/db2/V11.1 -n
```

```
Update instances
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  /opt/ibm/db2/V11.1/instance/db2iupdt $dbinst
done
```

```
Update and rebind all databases in all instances
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  su -l $dbinst -c "db2start"
  su -l $dbinst -c "/usr/local/bin/db2_offline_backup_all.sh"
  su -l $dbinst -c "/usr/local/bin/db2_update_all.sh"
  su -l $dbinst -c "/usr/local/bin/db2_rebind_all.sh"
done
```

```
Enable DB2 Administration Server
su -l dasusr1 -c "dasauto -on"
su -l dasusr1 -c "db2admin start"
```

```
startrpdomain db2inst1_harddb
chrp -o online db2_db2inst1_db2111-2_0-rg
chrg -o online db2_db2inst1_db2111-2_0-rg
lssam
```

# Uninstalling DB2

**Server: db2111-1, db2111-2**

Disable DB2 Fault Monitor

```
/opt/ibm/db2/V11.1/bin/db2fmcu -d 
telinit q
```

**Server: db2111-1, db2111-2**

Remove TSA cluster configuration

This will delete the cluster configuration in a nice way

```
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  su -l $dbinst -c "db2haicu -delete"
  rm ~${dbinst}/sqllib/cfg/db2ha.sys
  su - $dbinst db2_kill
done
```

This is a more brutal, but decisive clean-up of all the cluster configuration

```
/usr/sbin/rsct/install/bin/recfgct
```

**Server: db2111-1, db2111-2**

Undefine a cluster manager for all instances

```
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  su -l $dbinst -c "db2 update dbm cfg using CLUSTER_MGR NULL"
done
```

**Server: db2111-1, db2111-2**

Shutdown, and remove all instances

```
for dbinst in `/opt/ibm/db2/V11.1/instance/db2ilist`; do
  su -l $dbinst -c "db2 terminate; db2 force applications all; db2stop force; db2licd -end" && \
  /opt/ibm/db2/V11.1/bin/db2iauto -off $dbinst && \
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -K && \
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -k && \
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -f off && \
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -a off && \
  /opt/ibm/db2/V11.1/bin/db2fm -i $dbinst -T 100/200 && \
  /opt/ibm/db2/V11.1/instance/db2idrop $dbinst && \
  userdel -r $dbinst && \
  sed -i -e '/^db2c_${dbinst}.*$/d' /etc/services && \
  sed -i -e '/^DB2_${dbinst}_hadr.*$/d' /etc/services
done
```

Restore local hosts file to normal

```
sed -i 's/^#127\.0\.0\.2/127.0.0.2/g' /etc/hosts
if [ $HOSTNAME == db2111-1 ]; then sed -i -e '/^.*db2111-2$/d' /etc/hosts; else sed -i -e '/^.*db2111-1$/d' /etc/hosts; fi
```

**Server: db2111-1, db2111-2**

Stop, and remove DAS instance

```
su -l dasusr1 -c "dasauto -off"
su -l dasusr1 -c "db2admin stop"
/opt/ibm/db2/V11.1/instance/dasdrop
```

**Server: db2111-1, db2111-2**

Delete global users, and groups

```
userdel -r dasusr1
userdel -r db2fenc1
groupdel dasadm1
groupdel db2fadm1
groupdel db2iadm1
groupdel db2iusr1
groupdel db2irun1
```

**Server: db2111-1, db2111-2**

Uninstall all DB2 features, incl TSA etc

```
/opt/ibm/db2/V11.1/install/db2_deinstall -a
```

**Server: db2111-1, db2111-2**

Remove log files, old directories etc

```
rm -fr /net/main/srv/shared/db2 /tmp/db2* /tmp/installFixPack.log.* /tmp/SQLDIR.* /tmp/errmbatch /tmp/saved_errmbatch /opt/ibm/db2 /tmp/.com_ibm_tools_attach /tmp/installSAM.0000.log /tmp/uninstallSAM.1.log /tmp/uninstallSAMx /tmp/uninstallSAMx.out
```

/
