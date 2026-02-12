## 2006-SCSB-35 
Welcome! Go to our [Wiki page](https://github.com/softwarelab3/2006-SCSB-35/wiki) for the full index
# SETUP

Install Node and the javascript dependencies
https://nodejs.org/en/download/
```bash
npm install react-router-dom vite node npx
```
Install python and its dependencies
https://www.python.org/downloads/
```bash
pip install -r requirements.txt
```
Install mongodb Community edition
https://www.mongodb.com/try/download/community

!!IMPORTANT!!

Paste your Google Map API Key inside both .env files which can be found in /2ManyFoods, 
as well as in /2ManyFoods/2manyfoods-frontend.

# RUNNING
Navigate to /path/to/2006-SCSB-35/2ManyFoods/2manyfoods-frontend, and run
```bash
npm run dev
```
In a separate console start the mongodb server
```bash
cd 'C:/Program Files/MongoDB/Server/8.2/bin'
./mongod --port 27017 --dbpath "/path/to/db/2006-SCSB-35/2ManyFoods/db" (replace this with the path to the db folder)
```
In a third console, run the flask server
```bash
python -u /path/to/folder/2006-SCSB-35/2ManyFoods/main.py
```

TEAM: <br>
-Tan Jun Jie Terence (Documentation/Diagrams/Frontend/Backend) <br>
-Tan Zhong Liang (Documentation/Diagrams/Frontend)<br>
-Yan Hanxuan (Documentation/Diagrams)<br>
-Shahrel Chua Zong Yuan (Documentation/UI Design/Backend)<br>
-Kee Jun Xi, Ansel (Documentation/Backend)<br>
-Taing Meyling (Documentation/Backend/UI Design)<br>
-Zhan Yi Yun (Documentation/Backend/Technical Designer/Diagrams)<br>
