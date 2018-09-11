Guarda las modificaciones de los rubros.
## Llamada
### URI: "http://68.66.207.67:3113/sbrRubro/{docID}"
> {docID} es el "_id" del documento
### Método: PUT
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:** 

      {
        "rubro": "Fundas Brillantes",
        "activo": true
      }

## Respuestas
### Respuesta OK:
* **Status:** 202 ACCEPTED
* **JSON:**

      {
        "estado": "OK",
        "valor": "Fundas Brillantes",
        "mensaje": "Guardaste Fundas Brillantes"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "INVALID_PARAMS: Fundas Brillantes ya existe"
      }
