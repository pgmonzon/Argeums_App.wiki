Trae las locaciones que cumplen con el filtro del body.
## Llamada
### URI: "http://68.66.207.67:3113/locaciones/{orden}/{limite}"
> {orden} es el campo por el cual devuelve ordenado. Precedido del signo "-" lo devuelve en orden decreciente. Por ejemplo: "tipo_unidad" devuelve en orden creciente, "-tipo_unidad" devuelve en orden decreciente

> {limite} es la cantidad de documentos que devuelve, para traer todos poner "9999"

### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:**

      {
        "locacion": "",
        "direccion": ""
      }

  > Con el campo vacío devuelve todos los documentos, sino filtra por el valor

## Respuestas
### Respuesta OK:
* **Status:** 200 OK
* **JSON:**

      [
        {
          "id": "5af0a21ebbffc52f9045aa73",
          "locacion": "Jumbo",
          "direccion": "carlos casares 789 pilar",
          "latitud": "-",
          "longitud": "-",
          "activo": true,
          "borrado": false,
          "timestamp": "2018-05-07T15:59:42.508-03:00"
        },
        {
          "id": "5af0999fbbffc504289f7859",
          "locacion": "Fravega.",
          "direccion": "av. de los incas 987 caba",
          "latitud": "-",
          "longitud": "-",
          "activo": true,
          "borrado": false,
          "timestamp": "2018-05-07T15:39:16.653-03:00"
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
