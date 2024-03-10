# Dependancies
* Java 17
* docker
#  run  docker
go into the **root directory** of this repository and run 
```
docker-compose up -d --build
```sh

If you want to run a specific service
```
docker-compose up -d <service_name> --build
```sh

# issues
If this fails you might need admin privileges.
Make sure that the file backend/db/password.txt exists, you have to make this yourself

If you have issues connecting to the database try the following:

Make sure there is only 1 server running on port 5432

This can be check by running (on linux)
```
sudo lsof -i :5432
```sh
Also try deleting the volume and rerunning the compose command, this will create a fresh volume
do this with 
```
docker volume rm <project_directory_name>_postgres-data
```sh