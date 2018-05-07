Trae una locación.
## Llamada
### URI: "http://68.66.207.67:3113/locacion/{docID}"
> {docID} es el "_id" del documento
### Método: GET
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* Vacío

## Respuestas
### Respuesta OK:
* **Status:** 200 OK
* **JSON:**

      {
        "id": "5af0999fbbffc504289f7859",
        "locacion": "Fravega.",
        "direccion": "av. de los incas 987 caba",
        "latitud": "-",
        "longitud": "-",
        "activo": true,
        "borrado": false,
        "timestamp": "2018-05-07T15:39:16.653-03:00"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar ID",
        "mensaje": "INVALID_PARAMS: No encuentro el documento"
      }
