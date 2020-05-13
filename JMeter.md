# Configure JMeter in windows
Add User Variables add **JMETER_HOME ** followed by D:\Jmeter (Where Jmeter is installed) Next select **Path ** in User variables and add D:\Jmeter\bin(Where Jmeter bin path is)
Save and restart cmd
# Run JMeter test with cmd 
<pre>
jmeter -n –t test.jmx -l testresults.jtl
</pre>
Options 
<pre>
-n: It specifies JMeter is to run in non-gui mode
-t: Name of JMX file that contains the Test Plan
-l: Name of JTL(JMeter text logs) file to log results
-j: Name of JMeter run log file
-Jnb_thread: if you have a variable named ${__P(nb_thread, 1)} (always -J prefix before your variable)
</pre>

# Run test with external properties file : 
<pre>
jmeter -n -t test.jmx --systemPropertyFile CHEMIN_ABSOLU\config\application.properties
</pre>
# Script read external json and send it in body request :
<pre>
import groovy.json.*;
import java.time.*;
import java.time.format.DateTimeFormatter;

def jsonSlurper = new JsonSlurper()
File fl = new File('${urlPassage}')
def obj = jsonSlurper.parse(fl)
def DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
def LocalDateTime now = LocalDateTime.now();
obj.email = now.format(formatter)
log.info new JsonBuilder( obj ).toPrettyString()
log.info 'mail send : '+obj.email
vars.putObject("passage", new JsonBuilder( obj ).toPrettyString())
</pre>
with variables 
<pre>
passage : ${__P(passage)}
urlPassage : ${__P(urlPassage,C:/Users/imad/Desktop/passage.json)}
</pre>

<pre>
baseDir : ${__BeanShell(import org.apache.jmeter.services.FileServer; FileServer.getFileServer().getBaseDir();)}${__BeanShell(File.separator,)}
</pre>

<pre>
def uri = vars.get("baseDir").concat(vars.get("urlPassage"));
File f1 = new File(uri)
</pre>
# Create JMeter job in jenkins
...