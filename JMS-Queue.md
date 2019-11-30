The **JMS Queue** is used to receive Audit messages and then store it in Audit database.

Follow the steps bellow to Configure the JMS Queue:


* Run Wildfly CLI script `jbosscli.bat or .sh` inside the folder `WILDFLY_HOME/bin`

* On CLI, run the commands:
```
connect

jms-queue add --queue-address=auditqueue --durable=true --entries=["java:/jms/queue/auditqueue"]

quit
```
* Enter in Wildfly consele located in http://localhost:9990/console and follow the steps:
`Configuration ⇒ Subsystems / Subsystem ⇒ Messaging / Category ⇒ Server / Server ⇒ default / Settings ⇒ Destinations`

* Cick in `View` and select `JMS Queue`
* Check for the created queue.