![Pfad_Aeffchen_Screenshot](https://github.com/tappi287/pfadaeffchen/blob/master/res/Screenshot.PNG)

### Local Job Tab
Please refere to the [Remote Client Options](https://github.com/tappi287/pfadaeffchen/wiki/Remote-Client-Options) Wiki page. The options work the exact same way in the server Job Tab.

### Settings Tab
- Maya Version

    This will list the available Maya versions that are compatible(2016.5 and 2017 Update 5) and whose installation paths were found during startup.

- Valid IP subnets

    To avoid traffic on network hardware, for security reasons and to determine the correct network device to communicate with remote clients: Please enter your IP subnet(s) in which the server and clients should operate. Eg. 192.178.1; 192.110.10;

- [x] Process Job Queue

    En-/disable further processing of the Job queue. Unchecking this will stop working down the queue but finish currently running jobs.

### Buttons

- Enable Render Service

    En-/disable broadcasting the server adress to the network. When disabled: clients will not be able to connect. Already connected clients can still submit Jobs and receive status updates.

### Image Detection Window

- Force PSD Creation

    Force the Job currently in status Image Detection to immediately create a PSD File from already rendered frames and finish the job. Running Maya processes will not be killed and finish their tasks.