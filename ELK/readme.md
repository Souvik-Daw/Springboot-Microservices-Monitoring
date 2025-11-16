logging.file.name=/var/log/myapps/auth-service/app.log   (in app.prop to store logs in app.log)


Springboot -> Logstash -> ES -> Kibana 


View Logs in Kibana
->Open:http://localhost:5601
->Go to:Stack Management → Index Patterns → Create
->Use index pattern:demo-logs-*
->Select "no filter" as the time field.
You will now see logs from both log files.


In Discover 
-> Sort using timestamp 
-> show log msg 
-> Show level 


After Restart 
-> Kibana → Stack Management → Index Management -> Delete