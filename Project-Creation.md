# Create the Business Application Studio space
1.	Type: SAP Cloud Business Application
2.	When it's done, open a new terminal
3.	cf login
4.	npm config delete @sap:registry –u
5.	npm install –g hana-cli

# Create Project
1.	cds init <project_name>
2.	open the project’s own workspace
3.	Add to package.json>>cds

>     "hana": {
>         "deploy-format": "hdbtable"
>      }

4.	Create db/schema.cds
5.	npm install
6.	npm install hana-cli
7.	npm install @sap/cds-odata-v2-adapter-proxy -s
8.	Add to package.json>>cds

>     "build": {
>             "target": "gen",
>             "tasks": [{
>                     "src": "db",
>                     "for": "hana",
>                     "options": {
>                         "model": [
>                             "db",
>                             "srv" ]
>              } }, {
>                     "src": "srv",
>                     "for": "node-cf",
>                     "options": {
>                         "model": [
>                             "db",
>                             "srv"
>                         ]
>                     }
>        } ] }

9.	cds build
10.	hana-cli createModule
11.	cf create-service hana hdi-shared <db module name from mta.yaml> 
12.	cf create-service-key <db module name> <key name>
13.	hana-cli serviceKey <db module name> <key name> (it is saved in the <key name>-env.json)



