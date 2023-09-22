# Background

The main problem with IDP clustering is related to IDP [development](https://shibboleth.atlassian.net/wiki/spaces/IDP4/pages/1265631729/Clustering#Conversational-State) model. The target of this update is to try to make session serializable. Also in the session objects, there are several application level services which make this task much harder.

# Idea
The main target is to add Serialization support to the required beans and use Jetty session-store-jdbc to allow session clustering

# Thought
1. During serialization our custom code log `Skipping serialization of CLASS`--it's not major issue because objects like `class org.glassfish.json.JsonBuilderFactoryImpl`, `net.shibboleth.utilities.java.support.logic.PredicateSupport$$Lambda$535/0x000000010077e040@24a9de9c` IDP classes initialize on creation.
2. ~~The main target is to fix deserialization process and check if with current changes to IDP it's possible to use clustering.~~ After that, it will be clear whether or not to continue this work.

# Code an latest patches

The code and version below are for CE 4.5.2 and Jetty 10.0.15
```
git clone https://git.shibboleth.net/git/java-opensaml
git checkout 4.3.0
git clone https://git.shibboleth.net/git/java-identity-provider
git checkout 4.3.1
git clone https://git.shibboleth.net/git/java-support
git checkout 8.4.0

git clone https://github.com/eclipse/jetty.project
git checkout jetty-10.0.15

```
Apply patches to projects above: https://github.com/GluuFederation/oxShibboleth/tree/master/dev/clustering/patches
After applying all these patches it's possible to build any module of this projects with command like:
`mvn -Dmaven.test.skip=true clean package install`

# Build
Build next libraries and update manually `https://maven.gluu.org/maven/org/gluu/oxshibbolethIdp/4.5.2.Final/oxshibbolethIdp-4.5.2.Final.war`:

```
idp-attribute-api-4.3.1.jar, idp-authn-api-4.3.1.jar, idp-saml-api-4.3.1.jar, idp-ui-4.3.1.jar,
java-support-8.4.0.jar,
opensaml-core-4.3.0.jar, opensaml-messaging-api-4.3.0.jar, opensaml-profile-api-4.3.0.jar, opensaml-saml-api-4.3.0.jar,
opensaml-security-api-4.3.0.jar, opensaml-storage-impl-4.3.0.jar, opensaml-xmlsec-api-4.3.0.jar, opensaml-xmlsec-impl-4.3.0.jar
```

Build `jetty-server-10.0.15.jar` and deploy it into `jetty-home\lib` on Gluu CE server.

# CE deployment
1. Install and configure IDP.
2. Add session-store-jdbc module
```
su - jetty
/opt/jre/bin/java -jar /opt/jetty/start.jar jetty.home=/opt/jetty jetty.base=/opt/gluu/jetty/idp --add-module=session-store-jdbc
/opt/jre/bin/java -jar /opt/jetty/start.jar jetty.home=/opt/jetty jetty.base=/opt/gluu/jetty/idp --add-module=session-cache-null
/opt/jre/bin/java -jar /opt/jetty/start.jar jetty.home=/opt/jetty jetty.base=/opt/gluu/jetty/idp --add-module=ext
```
3. Update /opt/gluu/jetty/idp/start.d/session-store-jdbc.ini

```
...
db-connection-type=driver
jetty.session.jdbc.driverClass=com.mysql.jdbc.Driver
jetty.session.jdbc.driverUrl=jdbc:mysql://127.0.0.1:3306/session?user=session&password=secret
...
```

4. Download https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/8.0.33/mysql-connector-j-8.0.33.jar into /opt/gluu/jetty/idp/lib/ext
5. apt install mysql-server
6. mysql -u root -p

```
CREATE DATABASE session;
CREATE USER 'session'@'localhost' IDENTIFIED WITH mysql_native_password BY 'secret';
GRANT ALL PRIVILEGES ON session.* TO 'session'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT
```

7. service idp restart
8. tail -f 2023_08_18.jetty.log
9. Increase map column size:

```
ALTER TABLE `session`.`JettySessions` 
CHANGE COLUMN `map` `map` MEDIUMBLOB NULL DEFAULT NULL ;
```

10. Open https://samltest.id/start-idp-test and trigger login.
11. Current result: https://github.com/GluuFederation/oxShibboleth/tree/master/dev/clustering/jetty/result-2023-08-18.txt

# Problems
1. ~~There is an issue with deserialization object. I think in our jetty serialization code, there is bug which need to fix. We can take object in base64 from log and try deserialize to understand on which object it fails and fix after that serialization part.~~

# What next
1. After checking in cluster we should get more details if after de serialization there is no NPE and other issues... 
