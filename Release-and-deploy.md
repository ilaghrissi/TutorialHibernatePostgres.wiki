# Release steps
**Pre-release**
1. git checkout <YOUR_BRANCH>
2. git pull

**Release**
1. change pom version : <br/>
mvn versions:set -DnewVersion=x.y.z -DgenerateBackupPoms=false
2. run : mvn clean install
3. git commit -m "update to version **x.y.z**
4. create tag and push it: <br/>
git tag -a v**x.y.z** -m "my version x.y.z"   
git push origin v**x.y.z**

**Post-release**
1. change pom to next SNAPSHOT (x.y+1.z). if you want to delievre bug change bugFix (x.y.z+1) <br/>
mvn versions:set -DnewVersion=x.y+1.z-SNAPSHOT -DgenerateBackupPoms=false
2. commit and push : <br/>
git commit -m "update to v**x.y+1.z**" <br/>
git push -u origin <YOUR_BRANCH> <br/>

# Deploy steps
after clean install deploy your generated war in tomcat
1. Go to : $CATALINA_HOME/bin
2. Shutdown server : catalina.bat stop
3. Put your war in $CATALINA_HOME/bin/webapps
4. Run server : catalina.bat run
5. Go to : http://localhost:8080/<CONTEXT_OF_YOUR_APP>
