## Control Requests
Control request are made on following url  
`http://[ip]:[port]/raumserver/controller/[requestCommand]`

* **play**   
With the play request you can start playing the current loaded playlist for a zone or for all zones  
http://10.0.0.8:8080/raumserver/controller/play  
http://10.0.0.8:8080/raumserver/controller/play?id=Wohnzimmer
 
* **stop**  
With the stoprequest you can stopplaying the current loaded playlist for a zone or for all zones  
http://10.0.0.8:8080/raumserver/controller/stop  
http://10.0.0.8:8080/raumserver/controller/stop?id=Wohnzimmer
* pause
* next
* prev



## Data Requests
Datarequest are made on following url  
`http://[ip]:[port]/raumserver/data/[requestCommand]`