# PHP web application running in Docker container and run database as container

This application run with containerization concepts

## Step
1. Create Docker file
2. create database config setup file
3. create landing page for input data and it save to database

   
## Project Structure

docker-cont-db/

  ├── Dockerfile                 # file for create image
  
  ├── dbinc.info                # db configuration data
  
  ├── index.php                 # lading page


  App runs at **http://<ipaddress>/index.php**

## create a network
docker network create -d bridge mynetwork

**Simple build:**

docker build -t phpdbapp .

docker run -dit -p 80:80 --network=mynetwork phpdbapp

## docker container for mysql

docker run -e MYSQL_ROOT_PASSWORD=asd*** -e MYSQL_DATABASE=course -p 3306:3306 --network=mynetwork -v Mydatabase:/var/lib/mysql 
-dit  mysql:8.4 --mysql-native-password=ON













