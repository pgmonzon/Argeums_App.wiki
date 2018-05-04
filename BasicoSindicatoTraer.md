Trae un básico de sindicato.
## Llamada
### URI: "http://68.66.207.67:3113/basicoSindicato/{docID}"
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
        "id": "5ae6259fbbffc538c445f720",
        "basico_sindicato": "sindicato 01",
        "activo": false,
        "borrado": false,
        "timestamp": "2018-04-29T17:59:34.782-03:00"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar ID",
        "mensaje": "INVALID_PARAMS: No encuentro el documento"
      }
