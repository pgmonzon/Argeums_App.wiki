Cancela el viaje.
## Llamada
### URI: "http://68.66.207.67:3113/viajeCancelar/{docID}"
> {docID} es el "_id" del documento

### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:**

      {
        "observacion": "causa de la cancelación"
      }

## Respuestas
### Respuesta OK:
* **Status:** 202 Accepted
* **JSON:**

      {
        "estado": "OK",
        "valor": "Sin combustible",
        "mensaje": "Cancelaste sin combustible"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "5afdc6e3bbffc517440766198",
        "mensaje": "INVALID_PARAMS: Formato ID incorrecto"
      }
