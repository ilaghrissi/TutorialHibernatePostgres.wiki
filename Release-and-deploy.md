# Release steps
**Pre-release**
1. git checkout <YOUR_BRANCH>
2. git pull

**Release**
1. change pom version : mvn versions:set -DnewVersion=x.y.z -DgenerateBackupPoms=false
2. run : mvn clean install
3. git commit -m "update to version **x.y.z**
4. create tag and push it: <br/>
git tag -a v**x.y.z** -m "my version x.y.z"   
git push origin v**x.y.z**

**Post-release**
1. change pom to next SNAPSHOT (x.y+1.z) <br/>
if you want to delievre bug change bugFix (x.y.z+1) <br/>
git commit -m "update to v**x.y+1.z**" <br/>
git push -u origin <YOUR_BRANCH> <br/>

# Deploy
deploy your generated war after clean install in tomcat

