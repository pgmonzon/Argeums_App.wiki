Recupera los básicos de sindicato borrados.
## Llamada
### URI: "http://68.66.207.67:3113/basicoSindicatoRecuperar/{docID}"
> {docID} es el "_id" del documento
### Método: GET
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* Vacío

## Respuestas
### Respuesta OK:
* **Status:** 202 ACCEPTED
* **JSON:**

      {
        "estado": "OK",
        "valor": "sindicato 01",
        "mensaje": "Recuperaste sindicato 01"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar ID",
        "mensaje": "INVALID_PARAMS: No encuentro el documento"
      }
