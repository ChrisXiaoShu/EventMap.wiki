Welcome to the EventMap wiki!
# 系統架構
## System Structure
![](https://github.com/ChrisXiaoShu/EventMap/blob/master/structure.PNG)
##
## Folder structure
```
.
+-- src (code 相關檔案)
│   +-- mysite (project 主資料夾)
│   |   +-- map
│   |   |   +-- migrations (資料庫 migrations檔案)
│   |   |   +-- models.py (Map相關資料庫table設定)
│   |   |   
│   |   +-- mysite (主網頁設定相關檔案)
│   |   |
│   |   +-- faktory_client (faktory後端client服務)
│   |   |   +-- scripts (相關script放置位置，皆以manage.py runscript script_name運行)
│   |   |   
│   |   +-- faktory_worker (faktory後端worker服務)
│   |   |   +-- scripts (相關script放置位置，皆以manage.py runscript script_name運行)
│   |   |   
│   |   +-- manage.py
│   |
│   +-- Dockerfile (Django image 設定)
│   +-- test.py (uwsgi 測試檔)
│   
+-- faktory (後端MQ排程服務)
|   +-- Dockerfile (faktory image 設定)
|   
+-- docker-compose.yml (建立web container 和 faktory container compose file)
+-- index.html
+-- points.js (地圖相關點控制)
+-- points.json (最新活動資訊) 
```
# 前端
# 後端