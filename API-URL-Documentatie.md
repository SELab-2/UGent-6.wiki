# API Documentatie
Beschrijving van de endpoints.

Een online oplijsting is [hier](https://bp374g7bf9.apidog.io/) te vinden.

## Basis Url ##

De url waar elke endpoint op is gebouwd is (https://sel2-6.ugent.be/api/)

## Authenticatie ##

Om de api te kunnen gebruiken moet er in de header een token zitten van een succesvolle login aan de Ugent.
Ga naar (https://sel2-6.ugent.be/login) en log in om deze te genereren.

## Endpoints ##
### Vakken ##
#### Krijg alle vakken

Alle vakken waar je aan kan oplijsten.

- **URL:** `/courses`
- **Method:** `GET`
- **Parameters:** `None`
- **Response:** 
  - Status: 200 OK
   - Body:
    ```json
    {
      "courses": ["course1", "course2", "course3", ...]
    }
    ```
#### Informatie over 1 vak

Vraag info over 1 bepaald vak.

- **URL:** `/courses/{vak_naam}`
- **Method:** `GET`
- **parameters:**
  - `vak_naam` (required) - De naam van het vak waar je info van wil vragen
- **Response:** 
  - Status: 200 OK
   - Body:
    ```json
    {
      "course": {
        "courseName": "<name>",
        "courseId": "<id>",
        
      }
    }
    ```