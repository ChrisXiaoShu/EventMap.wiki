Welcome to the EventMap wiki!
## System Structure
![](https://github.com/ChrisXiaoShu/EventMap/blob/master/structure.PNG)
##
## Folder structure
```
.
+-- src (code)
│   +-- mysite (main project folder)
│   |   +-- map
│   |   |   +-- migrations
│   |   |   +-- models.py
│   |   |   
│   |   +-- mysite (web related setting file)
│   |   |
│   |   +-- faktory_client (producer code)
│   |   |   +-- scripts (using manage.py runscript script_name to run)
│   |   |   
│   |   +-- faktory_worker (web crawler worker code)
│   |   |   +-- scripts (using manage.py runscript script_name to run crawler worker)
│   |   |   
│   |   +-- manage.py
│   |
│   +-- Dockerfile (Django image)
│   +-- test.py
│   
+-- faktory (the MQ server)
|   +-- Dockerfile ( MQ server image )
|   
+-- docker-compose.yml (establish web container and faktory container compose file)
+-- index.html
+-- points.js (web map code)
+-- points.json (latest event point data) 
```