# Background

The main problem with IDP clustering is related to IDP [development](https://shibboleth.atlassian.net/wiki/spaces/IDP4/pages/1265631729/Clustering#Conversational-State) model. The target of this update is to try to make session serializable. Also in the session objects, there are several application level services which make this task much harder.

# Idea
1. Update IDP code to allow serialize session attributes.
2. Fix issue in spring-webflow serialization [code](https://github.com/spring-projects/spring-webflow/blob/2.5.1.RELEASE/spring-webflow/src/main/java/org/springframework/webflow/engine/impl/FlowSessionImpl.java#L160C28-L160C28) which led to NPE.
3. Write jetty [plugin](https://github.com/GluuFederation/oxCore/tree/version_4.5.3/jetty-session-store-jdbc-extended) to allow serialize big data and skip un-serialized (not required) objects.

# Benchmarking

In this testing test server has 8 CPU and 32 GiB of memory.

1. Test with 2 IDP instances with sessions serialization:

- Number of threads: 70
- Loop count: 30

![](https://github.com/GluuFederation/oxShibboleth/blob/master/dev/clustering/img/jetty_session_threads_70_pods_2.png)


- Number of threads 70
- Loop count: 215

![](https://github.com/GluuFederation/oxShibboleth/blob/master/dev/clustering/img/jetty_session_threads_70_pods_2_15k.png)

- CPU usage:

![](https://github.com/GluuFederation/oxShibboleth/blob/master/dev/clustering/img/jetty_session_threads_70_pods_2_cpu.png)

2. Test with 3 IDP instances with sessions serialization:

- Number of threads: 70
- Loop count: 30

![](https://github.com/GluuFederation/oxShibboleth/blob/master/dev/clustering/img/jetty_session_threads_70_pods_3.png)

- CPU usage:

![](https://github.com/GluuFederation/oxShibboleth/blob/master/dev/clustering/img/jetty_session_threads_70_pods_3_cpu.png)


3. Test with 2 IDP instances without sessions serialization but with sticky sessions:

- Number of threads: 70
- Loop count: 215

![](https://github.com/GluuFederation/oxShibboleth/blob/master/dev/clustering/img/sticky_session_threads_70_pods_2_15k.png)

- CPU usage:

![](https://github.com/GluuFederation/oxShibboleth/blob/master/dev/clustering/img/sticky_session_threads_70_pods_2_15k_cpu.png)

## Result description

1. IDP with session serialization works well but this adds additional CPU usage.
2. The main issue with IDP session is session objects size. Serialized data size is 80 KiB. As result serialization/de-serialization requires a lot of CPU resources. It's possible to significantly reduce CPU load by implementing `Externalizable` interface in serializable objects. This should allows to get similar CPU load picture in compare to tests with sticky sessions.
3. According to MySQL CPU usage sessions serialization not adds BIG DB load. Also it's possible to store IDP session data and oxAuth session data in second DB if needed.

# Thought
1. During serialization our jetty serialization plugin log `Skipping serialization of CLASS`. It's not major issue because variables with objects like `class org.glassfish.json.JsonBuilderFactoryImpl`, `net.shibboleth.utilities.java.support.logic.PredicateSupport$$Lambda$535/0x000000010077e040@24a9de9c`, etc IDP classes initialize on creation.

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
2. Download jetty module `session-store-jdbc-extended` [configuration](https://maven.gluu.org/maven/org/gluu/jetty/session-store-jdbc-extended/10.0.15/session-store-jdbc-extended-10.0.15-config.jar) and unpack it into `/opt/jetty-10.0/jetty-home-10.0.15`. `META-INF` folder is not needed and must be omitted during unpack. Make sure that jetty and plugin version is the same.
3. Download jetty module `session-store-jdbc-extended` [library](https://maven.gluu.org/maven/org/gluu/jetty/session-store-jdbc-extended/10.0.15/session-store-jdbc-extended-10.0.15.jar) and put it into `/opt/jetty-10.0/jetty-home-10.0.15/lib`. Make sure that jetty and plugin version is the same.

2. Add `session-store-jdbc-extended` and other required modules
```
su - jetty
/opt/jre/bin/java -jar /opt/jetty/start.jar jetty.home=/opt/jetty jetty.base=/opt/gluu/jetty/idp --add-module=session-store-jdbc-extended
/opt/jre/bin/java -jar /opt/jetty/start.jar jetty.home=/opt/jetty jetty.base=/opt/gluu/jetty/idp --add-module=session-cache-null
/opt/jre/bin/java -jar /opt/jetty/start.jar jetty.home=/opt/jetty jetty.base=/opt/gluu/jetty/idp --add-module=ext
```
3. Update /opt/gluu/jetty/idp/start.d/session-store-jdbc-extended.ini

```
...
#jetty.session.lockTime.millis=1000
#jetty.session.serialization.log.skipped=true
...
db-connection-type=driver
jetty.session.jdbc.driverClass=com.mysql.jdbc.Driver
jetty.session.jdbc.driverUrl=jdbc:mysql://127.0.0.1:3306/session?user=session&password=secret
...
```
4. Update /opt/gluu/jetty/idp/start.d/session-cache-null.ini
```
...
jetty.session.saveOnCreate=true
#jetty.session.removeUnloadableSessions=false
jetty.session.flushOnResponseCommit=true
...
```
5. Download https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/8.0.33/mysql-connector-j-8.0.33.jar into /opt/gluu/jetty/idp/lib/ext
6. apt install mysql-server
7. mysql -u root -p

```
CREATE DATABASE session;
CREATE USER 'session'@'localhost' IDENTIFIED WITH mysql_native_password BY 'secret';
GRANT ALL PRIVILEGES ON session.* TO 'session'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT
```
8. service idp restart
9. tail -f 2023_08_18.jetty.log
10. Open https://samltest.id/start-idp-test and trigger login.
10. Current result: https://github.com/GluuFederation/oxShibboleth/tree/master/dev/clustering/jetty/result-2023-08-18.txt

Jetty module `session-store-jdbc-extended` has 2 additional properties:
 - `jetty.session.lockTime.millis` allow to configure delay between session persistence and loading.
 - `jetty.session.serialization.log.skipped` allow to specify if module should log skipped (un-serialized) objects and their classes.

# Problems
1. ~~There is an issue with deserialization object. I think in our jetty serialization code, there is bug which need to fix. We can take object in base64 from log and try deserialize to understand on which object it fails and fix after that serialization part.~~

# What next
1. After checking in cluster we should get more details if after de serialization there is no NPE and other issues... 
