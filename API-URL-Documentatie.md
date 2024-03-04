# API Documentatie
Beschrijving van de endpoints.

## Basis Url ##

De url waar elke endpoint op is gebouwd is (https://sel2-6.ugent.be/api)

## Authenticatie ##

Om de api te kunnen gebruiken moet er in de header een token zitten van een succesvolle login aan de Ugent.
Ga naar (https://sel2-6.ugent.be/login) en log in om deze te genereren.

## Endpoints ##
## Vakken ##
### Krijg alle vakken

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
## 