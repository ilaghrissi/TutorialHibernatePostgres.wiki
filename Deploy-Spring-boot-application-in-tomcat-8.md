**Step 1 : Initialize the Servlet context required by Tomcat by implementing the SpringBootServletInitializer interface**
<pre>@SpringBootApplication
public class TutorialHibernatePostgresApplication extends SpringBootServletInitializer{
 ...
}</pre> 

**Step 2 : Modify the final WAR file name to avoid including version numbers:**

`<build>`<br/>
    `<finalName>${artifactId}</finalName>`<br/>
    `...`<br/>
`</build>`<br/>

**Step 3 : Make the embedded servlet container as provided**

`<dependency>`<br/>
   `<groupId>org.springframework.boot</groupId>`<br/>
   `<artifactId>spring-boot-starter-tomcat</artifactId>`<br/>
   `<scope>provided</scope>`<br/>
`</dependency>`<br/>

**Step 4 : Execute command "mvn clean install" and copy war from target to webapps**

and run
* On Windows: `%CATALINA_HOME%\bin\startup.bat` Or `%CATALINA_HOME%\bin\catalina.bat start`
* On Linux `$CATALINA_HOME/bin/startup.sh`

NB : if you want to start tomcat with a specific profile you have to create on %CATALINA_HOME%\bin : 

**Linux :**
Create setenv.sh and update it with following:
export SPRING_PROFILES_ACTIVE=dev

**Windows:**
Create setenv.bat and update it with following:
set SPRING_PROFILES_ACTIVE=dev

NB 2 : if you want to start tomcat with external application.properties in the environnement <br/>
`export CATALINA_OPTS="-Dspring.config.location=/opt/apache-tomcat/lib/application.dev.yml"`