Guarda las modificaciones del personal.
## Llamada
### URI: "http://68.66.207.67:3113/personal/{docID}"
> {docID} es el "_id" del documento
### Método: PUT
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:** 

      {
        "apellido": "García Monzón",
        "nombre": "Patricio Eduardo",
        "categoria_id": "5aea593cbbffc51d381de153",
        "propio": true,
        "basicoSindicato_id": "5aeb65edbbffc51e48bb5caf",
        "comision": 20,
        "curso": "2018-05-05T20:03:21.567Z",
        "lnh": "2018-05-06T20:03:21.567Z",
        "registro": "2018-05-15T20:03:21.567Z",
        "activo": true
      }

## Respuestas
### Respuesta OK:
* **Status:** 202 ACCEPTED
* **JSON:**

      {
        "estado": "OK",
        "valor": "García Monzón",
        "mensaje": "Guardaste García Monzón"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "INVALID_PARAMS: García Monzón ya existe"
      }
