# Jenkins
In this article we use  : **Jenkins ver. 2.190.3**
## Configure jenkins global environnemnt 
1. Go to **Manage jenkins**
2. Got to **Global Tool Configuration**
* **Add JDK** -> specify Name : JAVA and JAVA_HOME : C:\Program Files\Java\jdk1.8.0_171\
* **Add git** -> specify Name : GIT and Path to git executable : C:\Program Files\Git\bin\git.exe
* **Add MAVEN** -> specify Name : MAVEN and MAVEN_HOME : E:\Dev Tools\apache-maven-3.5.3\
* **Save**
## Create Jobs
### Build a specific branch/tag of maven project
### Deploy a specific version in a specific environnement
### Release a specific branch
### Job after every merge in master run steps: build -> run sonar -> deploy