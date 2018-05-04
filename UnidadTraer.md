Trae una unidad.
## Llamada
### URI: "http://68.66.207.67:3113/unidad/{docID}"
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
        "id": "5aeb717ebbffc5253c4e67fd",
        "unidad": "KPN 196",
        "propia": false,
        "vtv": "2018-05-05T17:03:21.567-03:00",
        "ruta": "2018-05-06T17:03:21.567-03:00",
        "poliza": "2018-05-15T17:03:21.567-03:00",
        "seguro": "2018-05-22T17:03:21.567-03:00",
        "activo": true,
        "borrado": false,
        "timestamp": "2018-05-03T17:36:24.129-03:00"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar ID",
        "mensaje": "INVALID_PARAMS: No encuentro el documento"
      }
