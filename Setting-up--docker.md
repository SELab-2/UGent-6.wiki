
# pigeonHole setup

## Dependencies
Ensure you have the following installed on your system:
* Java 17
* Docker
* npm

## Project Structure
The project is composed of four main parts:
* Express Server
* Backend Application
* Frontend Application
* Database

## Environment Setup
1. Fill in the `.env.template` file with your specific configuration and rename it to `.env`.
2. Run `envBuilder.py` to set up the environment variables.

## Running the Project

### Database
To start the database, navigate to the root directory of this repository and execute the following command:

```bash
docker-compose up -d --build
```

For running the production version with nginx support, use:

```bash
docker-compose -f docker-compose.prod.yaml up -d --build
```

### Backend
Navigate to `backend/app/` and execute the following commands:

```bash
gradle build
gradle run
```

### Frontend
Navigate to the frontend directory and execute:

```bash
npm install
npm start
```

### Express Server
Navigate to `backend/web-bff/app` and execute:

```bash
npm install
npm start
```

## Troubleshooting
If you encounter any issues while running the project, try the following:

* If the `docker-compose` command fails, you might need admin privileges. Try running the command with `sudo`.

* Ensure the file `backend/db/password.txt` exists. You have to create this file yourself.

* If you have issues connecting to the database, ensure there is only one server running on port 5432. You can check this by running the following command on Linux:

```bash
sudo lsof -i :5432
```

* If the above steps don't resolve the issue, try deleting the Docker volume and rerunning the `docker-compose` command. This will create a fresh volume. You can delete the volume with the following command:

```bash
docker volume rm <project_directory_name>_postgres-data
```

Replace `<project_directory_name>` with the name of your project directory.