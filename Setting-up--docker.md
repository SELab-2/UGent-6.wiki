# Dependancies
* Java 17
* docker

# build backend
Go into the backend/app folder and run this command:
### linux/mac
```bash
./gradlew build
```
### windows
```powershell
gradlew build
```

#  run  docker
go into the root directory of this repository and run 
```
docker-compose up -d
``` 
# issues
If this fails you might need admin privileges.
Make sure that the file backend/db/password.txt exists, you have to make this yourself