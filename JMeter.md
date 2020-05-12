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
# Create JMeter job in jenkins
...