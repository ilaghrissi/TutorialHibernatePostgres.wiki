# Configure sonar in local

**Step 1: Download sonar zip from<br/>**
https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-7.5.zip

**Step 2: create postgres database named : sonarqube <br/>**

**Step 3: after extracting zip add this properties in sonarqube-7.5\conf\sonar.properties <br/>**
`sonar.jdbc.username=postgres (your username)`<br/>
`sonar.jdbc.password=root (your password)`<br/>
`sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube`<br/>

**Step 4: run sonar with command line StartSonar.bat : <br/>**
sonarqube-7.5\bin\windows-x86-64> StartSonar.bat

**Step 5:**
run command line "mvn clean install" in your local project
run command line "mvn sonar:sonar" always in your local project

**Step 6:**
acces to sonar with : http://localhost:9000

**NB : every change of your code, you should redo the step 5 in order to refrech statistics.**

# Configure sonar with jenkins in local project
Step 1 : add new file 'sonar-project.properties' in root of your project near to pom.xml with properties : 
`# Required metadata`<br/>
`sonar.projectKey=TutorialHibernatePostgres`<br/>
`sonar.projectName=Simple Java project analyzed with the SonarQube Runner`<br/>
`sonar.projectVersion=1.0`<br/>

`# Comma-separated paths to directories with sources (required)`<br/>
`sonar.sources=src`<br/>
`sonar.java.binaries=target`<br/>

`# Language`<br/>
`sonar.language=java`<br/>

`# Encoding of the source files`<br/>
`sonar.sourceEncoding=UTF-8`<br/>

Step 2: in jenkins section 'Post Steps' <br/>
Add Execute SonarQube Scanner

# Configure sonar with jenkins in git project
Instead of creating a file add all the properties in 'Analysis properties'