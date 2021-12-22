
# System Requirements

* Docker lastest https://www.docker.com/products/docker-desktop
* SQL Management Studio https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15
* Postman https://www.postman.com/downloads/

# Install SQL container **IMPORTANT DO THIS AT FIRST**

1. Open a terminal window and paste the following command
`docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=xchange_2021" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2019-latest`
2. If it doesn't run, try first the following command 
`docker pull mcr.microsoft.com/mssql/server`
3. The container will start automatically
4. Ensure the port is `172.17.0.2` with the command `docker inspect container_name` where container_name is the name of the container in docker desktop
5. Go to the bak file location with command `cd path_of_bak_file` and copy the bak file into the docker container with the following command: 
`docker cp xchange.bak container_name:/var/opt/mssql/data/xchange.bak` where container_name is the name of the container in docker desktop
6. Open SQL server management studio. When asking for connection, place the server name localhost, the user sa and the password xchange_2021
7. Right click on **Database** folder and select **New Database**
8. In Databse name field put **xchange** and click OK
9. Ensure xchange database is showing on database folder, if not, try refreshing the folder
10. Right click over xchange database and select `Tasks > Restore > Database`
11. On Restore window, select Device as source and click the select file button `...`
12. On backup device window select Add button and go to location `/var/opt/mssql/data`
13. Select the `xchange.bak` file we previously put into container and click Ok in both windows
14. In Restore window select Options tab
15. Check `Overwrite the existing database (WITH REPLACE)` option as Restore options and click OK
16. The restore will finish with success and database must be loaded with contents, if not, please share the error message.


***

# Docker import images
1. Download docker image files and don't unzip
2. Go to the folder containing the tar files
3. Load the image files using the following commands:
`docker load -i sql.tar`
`docker load -i neo4j.tar`
`docker load -i xchange.tar`
4. Start Docker Desktop.
5. Find the Container/Image you want to start.
6. Make sure to select the Port you would like your local application to communicate with the exposed port via TCP (default) on the running Container.
    7474 and 7687 for Neo4j
    1433 for SQL
    8080 for XChange
7. Click Run and the container must start running
8. Ensure running xchange container at the end, because it needs the database services to be running

***


# Test the API
We need to use Postman for testing the endpoints

1. Open Postman for desktop
2. Go to the Collections tab and select Import option
3. In the Import window, select File tab and load the JSON collection file https://drive.google.com/file/d/1FT4OEskibjljg5DPdwMAlFsvKzU3g7Xp/view?usp=sharing
4. Select Import and a new folder will appear on the collections tab
5. Select one of the requests i.e. Create Task
6. In the request window, go to Body section and there will be some data to input.
7. We can update that data, the Id fields are not necessary
8. To test the endpoint we can click Send blue button
9. The response will be shown in the Response section
10. IMPORTANT: all the containers must be running

***

# Open SQL database
1. Open SQL Server Management Studio
2. When asking for connection, place the server name localhost, the user sa and the password xchange_2021
3. Navigate inside Databases and open xchange database and tables, there will be users and groups tables.

***

# Open Neo4J database
1. Open Docker Desktop
2. Select the neo4j container and click "Open in the browser"
3. An URL will be open in the browser and the default database (neo4j) is selected to navigate
4. We can make some Cypher queries