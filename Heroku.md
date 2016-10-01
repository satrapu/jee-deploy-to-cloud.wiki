[Heroku](https://www.heroku.com/) is a cloud platform which doesn't natively support JEE applications, but it does support running JVM processes, like the classic JAR runner: **"java -jar ..."**.  
The solution is packaging the JEE application along with a JEE server in a JAR file (aka [uberjar](http://stackoverflow.com/a/11947093/5786708)) and have Heroku run it.  
There are several JEE servers which provide an "embedded" mode, like: [GlassFish](https://glassfish.java.net/docs/4.0/embedded-server-guide.pdf), [Payara Micro Edition](http://www.payara.fish/payara_micro) and others.  
Another way of providing such a JAR is using [WildFly Swarm](http://wildfly-swarm.io/), a free open-source tool, which allows packaging the JEE application and only the needed JEE APIs (CDI, EJB, JPA, JSF, etc.) implementations - thus the term **"just enough app server"**.  
Antonio Goncalves has a very nice presentation regarding this term: [Just Enough App Server with WildFly Swarm](https://antoniogoncalves.org/2016/07/13/just-enough-app-server-with-wildfly-swarm/).

Heroku documentation can be found [here](https://devcenter.heroku.com/).

Below you may find the steps needed to run the sample application on Heroku packaged as a WildFly Swarm uberjar:  
+ On Heroku cloud platform
    + Create an account
        + Heroku offers [several plans](https://www.heroku.com/pricing), among which there is the free one, with just enough resources to run a Java process starting a WildFly Swarm instance
    + Create an application
        + Provide a name
        + Select a runtime
    + Add Java buildpack
        + Since Heroku needs to start a Java process, add a [Java buildpack](https://elements.heroku.com/buildpacks/heroku/heroku-buildpack-java) to the new application
    + Add the following Maven related [Config Vars](https://github.com/heroku/heroku-buildpack-java#customize-maven):
        + MAVEN_CUSTOM_GOALS = **package** (the build will invoke the "package" Maven goal, i.e. will generate the **-swarm.jar** file)
        + MAVEN_CUSTOM_OPTS = **-Pheroku** (the build will use the "heroku" Maven profile)
        + MAVEN_JAVA_OPTS (optional config var, used for customizing the behavior of the Java process hosting the Maven build)
        More information regarding Heroku config vars can be found [here](https://devcenter.heroku.com/articles/config-vars).
    + Add a PostgreSQL database
        + Pick the **Hobby Dev - Free** plan which comes with a 10k rows free quota
+ On your local machine
    + Install [Heroku Toolbelt](https://toolbelt.heroku.com/)
       + This tool is needed in order to interact with a remote Heroku account and its assets (dynos, databases, etc.)
       + More information regarding this tool is available [here](https://devcenter.heroku.com/categories/command-line)
    + Add [**system.properties**](https://github.com/satrapu/jee-deploy-to-cloud/blob/master/system.properties) file
        + This file should contain the JDK and Maven versions to use:
        ````
        java.runtime.version=1.8
        maven.version=3.3.9
        ````
    + Add [**Procfile**](https://github.com/satrapu/jee-deploy-to-cloud/blob/master/Procfile) file
        + This file should contain the Heroku worker definitions:
        ````
        web: java -jar target/jee-deploy-to-cloud-swarm.jar -Dswarm.http.port=$PORT
        ````
        The **web** keyword represents a web worker definition which will start a JAR file and will pass as system property the PORT variable; if the web worker is not using this port in 90 seconds, Heroku will kill the worker.  
        More information regarding the Procfile can be found [here](https://devcenter.heroku.com/articles/procfile).  
        The **-Dswarm.http.port** system property represents the port used by WildFly Swarm for listening to HTTP requests.
    + Setup WildFly Swarm
        + This setup is done via the **heroku** Maven profile
        + Add only the needed fractions: 
            + cdi - injects dependencies via @Inject
            + datasources - needed for deploying a datasource pointing to the Heroku managed PostgreSQL database
            + ejb - provides the PersistenceService stateless EJB
            + jpa-postgresql - provides a JPA provider able to communicate with a PostgreSQL database
        + Configure the WildFly Swarm [bootstrapper class](https://github.com/satrapu/jee-deploy-to-cloud/blob/master/src/main/java/ro/satrapu/jeedeploytocloud/WildFlySwarmBoostrapper.java) which will deploy the datasource and the JEE application.  
          This class expects to find a **DATABASE_URL** system environment variable which points to a Heroku managed PostgreSQL database, as documented [here](https://devcenter.heroku.com/articles/heroku-postgresql#jdbc).  
          One can connect to this remote database from the local machineby specifying the **sslmode=require** parameter inside the JDBC URL.
    + Perform Git deploy - Heroku supports [different deployment models](https://devcenter.heroku.com/categories/deployment), but (for now) this wiki page will document [git deployment model](https://devcenter.heroku.com/articles/git)
        + Navigate to the root of the Git repository containing the source code:
        ````
        cd <PATH_TO_LOCAL_GIT_REPOSITORY>
        ````
        + Add Heroku Git repository as a remote to the local one:
        ````
        heroku git:remote -a <HEROKU_APPLICATION_NAME>
        ````
        + Trigger Heroku Git deploy:
        ````
        git push heroku <LOCAL_GIT_BRANCH_NAME>
        ````
    + Monitor Heroku [logs](https://devcenter.heroku.com/articles/logging) (tail of the last 100 lines):
    ````
    heroku logs -a <HEROKU_APPLICATION_NAME> -t -n 100
    ````
    + [Run Heroku application](https://devcenter.heroku.com/articles/heroku-local):
    ````
    heroku local -e <PATH_TO_ENVIRONMENT_FILE> -f <PATH_TO_PROCFILE_FILE> 
    ````
    The **-e** argument value represents the path to a file supposed to contain the system environment properties (i.e. DATABASE_URL); the **-f** argument value represents the path to a file supposed to contain Heroku worker definitions (i.e. web).
    + Debug Heroku application
        + Using IntelliJ IDEA - see [here](https://www.jetbrains.com/help/idea/2016.2/getting-started-with-heroku.html) and [here](https://www.jetbrains.com/help/idea/2016.2/run-debug-configuration-heroku-deployment.html)

