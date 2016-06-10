## Requests

* [Control Requests](#control-requests)
* [Data Requests](#data-requests)
* [General query values](#general-query-values)
 
 
## Control Requests
Control request are made on following url  
`http://[ip]:[port]/raumserver/controller/[requestCommand]`

* **play**   
With this request you can start or resume playing the current playlist for a zone or for all zones  
http://10.0.0.1:8080/raumserver/controller/play  
http://10.0.0.1:8080/raumserver/controller/play?id=Wohnzimmer
 
* **stop**  
With this request you can stop playing the current playlist for a zone or for all zones  
http://10.0.0.1:8080/raumserver/controller/stop  
http://10.0.0.1:8080/raumserver/controller/stop?id=Wohnzimmer

* **pause**  
With this request you can pause playing the current playlist for a zone or for all zones  
http://10.0.0.1:8080/raumserver/controller/pause  
http://10.0.0.1:8080/raumserver/controller/pause?id=Wohnzimmer

* **next**  
With this request you can jump to the next track of the current playlist for a zone or for all zones  
http://10.0.0.1:8080/raumserver/controller/next  
http://10.0.0.1:8080/raumserver/controller/next?id=Wohnzimmer

* **prev**  
With this request you can jump to the prev track of the current playlist for a zone or for all zones  
http://10.0.0.1:8080/raumserver/controller/prev  
http://10.0.0.1:8080/raumserver/controller/prev?id=Wohnzimmer


## Data Requests
Datarequest are made on following url  
`http://[ip]:[port]/raumserver/data/[requestCommand]`