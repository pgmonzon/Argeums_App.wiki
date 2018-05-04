Crea nuevas unidades.
## Llamada
### URI: "http://68.66.207.67:3113/unidad"
### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:** 

      {
        "unidad": "KPN 196",
        "vtv": "2018-05-05T20:03:21.567Z",
        "ruta": "2018-05-06T20:03:21.567Z",
        "poliza": "2018-05-15T20:03:21.567Z",
        "seguro": "2018-05-22T20:03:21.567Z",
        "propia": true,
        "activo": true
      }

## Respuestas
### Respuesta OK:
* **Status:** 201 CREATED
* **JSON:**

      {
        "estado": "OK",
        "valor": "KPN 196",
        "mensaje": "Agregaste KPN 196"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "INVALID_PARAMS: KPN 196 ya existe"
      }
