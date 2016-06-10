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
With this request request you can pause playing the current playlist for a zone or for all zones  
http://10.0.0.1:8080/raumserver/controller/pause  
http://10.0.0.1:8080/raumserver/controller/pause?id=Wohnzimmer

* pause
* next
* prev



## Data Requests
Datarequest are made on following url  
`http://[ip]:[port]/raumserver/data/[requestCommand]`