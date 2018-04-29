Crea nuevos tipos de unidades.
## Llamada
### URI: "http://68.66.207.67:3113/tipoUnidad"
### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:** 

      {
        "tipo_unidad": "Semi Remolque",
        "activo": true
      }

## Respuestas
### Respuesta OK:
* **Status:** 201 CREATED
* **JSON:**

      {
        "estado": "OK",
        "valor": "Semi Remolque",
        "mensaje": "Agregaste Semi Remolque"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "INVALID_PARAMS: Semi Remolque ya existe"
      }
