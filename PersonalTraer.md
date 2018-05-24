Trae un personal.
## Llamada
### URI: "http://68.66.207.67:3113/personal/{docID}"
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
        "id": "5aeb7d60bbffc504a43a9ce5",
        "apellido": "García Monzón",
        "nombre": "Patricio Eduardo",
        "celular": "15 4456 8819",
        "direccion": "Av.Rivadavia 18026, Morón",
        "latitud": "-38.456465",
        "longitud": "-58.45681",
        "categoria_id": "5aea593cbbffc51d381de153",
        "propio": true,
        "basicoSindicato_id": "5aeb65edbbffc51e48bb5caf",
        "comision": 20,
        "curso": "2018-05-05T17:03:21.567-03:00",
        "lnh": "2018-05-06T17:03:21.567-03:00",
        "registro": "2018-05-15T17:03:21.567-03:00",
        "fechaAlta": "0001-01-01T00:00:00Z",
        "fechaBaja": "0001-01-01T00:00:00Z",
        "activo": true,
        "borrado": false,
        "timestamp": "2018-05-03T18:26:40.588-03:00"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar ID",
        "mensaje": "INVALID_PARAMS: No encuentro el documento"
      }
