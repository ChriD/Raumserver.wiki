## Control Requests
Control request are made on following url  
`http://[ip]:[port]/raumserver/controller/[requestCommand]`

* [play](#play)
* stop
* pause
* next
* prev

##### Play
With the play request you can start playing the current loaded playlist for a zone or for all zones
> http://10.0.0.8:8080/raumserver/controller/play?  
> http://10.0.0.8:8080/raumserver/controller/play?id=Wohnzimmer



## Data Requests
Datarequest are made on following url  
`http://[ip]:[port]/raumserver/data/[requestCommand]`