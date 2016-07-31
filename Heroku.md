[Heroku](https://www.heroku.com/) is a cloud platform which doesn't natively support JEE applications, but it does support running JVM processes, like the classic JAR runner: **"java -jar ..."**.  
The solution is packing the JEE application along with a JEE server in a JAR file (aka [uberjar](http://stackoverflow.com/a/11947093/5786708)) and have Heroku run it.  
There are several JEE servers which provide an "embedded" mode, like: [GlassFish](https://glassfish.java.net/docs/4.0/embedded-server-guide.pdf), [Payara Micro Edition](http://www.payara.fish/payara_micro) and others.  
Another way of providing such a JAR is using [WildFly Swarm](http://wildfly-swarm.io/), a free open-source tool, which allows packing the JEE application and only the needed JEE APIs (CDI, EJB, JPA, JSF, etc.) - thus the term **"just enough app server"**.  
Antonio Goncalves has a very nice presentation regarding this term: [Just Enough App Server with WildFly Swarm](https://antoniogoncalves.org/2016/07/13/just-enough-app-server-with-wildfly-swarm/).

Below you may find the steps needed to run the sample application on Heroku:  
+ Heroku
    + Create an account
    + Create an application
    + Add Java buildpack
    + Setup Maven build
    + Add a PostgreSQL database
+ Local Machine
    + Install Heroku Toolbelt
    + Add **system.properties** file
    + Add **Procfile** file
    + Setup WildFly Swarm
    + Add Heroku Git repository as a remote
    + Perform Git deploy

