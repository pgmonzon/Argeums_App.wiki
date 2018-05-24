Trae el personal que cumple con el filtro del body.
## Llamada
### URI: "http://68.66.207.67:3113/personales/{orden}/{limite}"
> {orden} es el campo por el cual devuelve ordenado. Precedido del signo "-" lo devuelve en orden decreciente. Por ejemplo: "tipo_unidad" devuelve en orden creciente, "-tipo_unidad" devuelve en orden decreciente

> {limite} es la cantidad de documentos que devuelve, para traer todos poner "9999"

### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:**

      {
        "apellido": "",
        "nombre": ""
      }

  > Con el campo vacío devuelve todos los documentos, sino filtra por el valor

## Respuestas
### Respuesta OK:
* **Status:** 200 OK
* **JSON:**

      [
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
        },
        {
          "id": "5aecd259bbffc52838a78301",
          "apellido": "García Monzónes",
          "nombre": "Patricio",
          "celular": "15 4456 8819",
          "direccion": "Av.Rivadavia 18026, Morón",
          "latitud": "-38.456465",
          "longitud": "-58.45681",
          "categoria_id": "5aea593cbbffc51d381de153",
          "propio": true,
          "basicoSindicato_id": "5aeb65edbbffc51e48bb5caf",
          "comision": 20.55,
          "curso": "2018-05-05T17:03:21.567-03:00",
          "lnh": "2018-05-06T17:03:21.567-03:00",
          "registro": "2018-05-15T17:03:21.567-03:00",
          "fechaAlta": "0001-01-01T00:00:00Z",
          "fechaBaja": "0001-01-01T00:00:00Z",
          "activo": true,
          "borrado": false,
          "timestamp": "2018-05-04T18:36:25.611-03:00"
        },
        {
          "id": "5aecd259bbffc52838a78301",
          "apellido": "García Monzónes",
          "nombre": "Patricio",
          "celular": "15 4456 8819",
          "direccion": "Av.Rivadavia 18026, Morón",
          "latitud": "-38.456465",
          "longitud": "-58.45681",
          "categoria_id": "5aea593cbbffc51d381de153",
          "propio": true,
          "basicoSindicato_id": "5aeb65edbbffc51e48bb5caf",
          "comision": 20.55,
          "curso": "2018-05-05T17:03:21.567-03:00",
          "lnh": "2018-05-06T17:03:21.567-03:00",
          "registro": "2018-05-15T17:03:21.567-03:00",
          "fechaAlta": "0001-01-01T00:00:00Z",
          "fechaBaja": "0001-01-01T00:00:00Z",
          "activo": true,
          "borrado": false,
          "timestamp": "2018-05-04T18:36:25.611-03:00"
        }
      ]

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "INVALID_PARAMS: No puedo ordenar por -tipo"
      }
