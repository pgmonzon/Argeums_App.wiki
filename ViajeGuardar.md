Guarda las modificaciones de los viajes.
## Llamada
### URI: "http://68.66.207.67:3113/viaje/{docID}"
> {docID} es el "_id" del documento
### Método: PUT
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:** 

      {
        "fechaHora": "2018-05-16T06:30:00.000Z",
        "cliente_id": "5af1e0f4bbffc50e745bddba",
        "cliente": "clie 02",
        "tipoUnidad_id": "5ae9fe86bbffc50f500237de",
        "tipoUnidad": "semi",
        "transportista_id": "5af1fb67bbffc539f09c9b7d",
        "transportista": "Alrama",
        "unidad_id": "5aeb717ebbffc5253c4e67fd",
        "unidad": "KPN 198",
        "personal_id": "5aeb7d60bbffc504a43a9ce5",
        "personal": "Juan Perez",
        "peajes": 235.48,
        "observaciones": "sdfsdfsdfsdfs",
        "kilometraje": 90,
        "paradas": [
          {
            "locacion_id": "5af1b5a7bbffc520fc7e31c4",
            "locacion": "Depósito"
          },
          {
            "locacion_id": "5af0999fbbffc504289f7859",
            "locacion": "Intermedia"
          }
        ]
      }

## Respuestas
### Respuesta OK:
* **Status:** 202 ACCEPTED
* **JSON:**

      {
        "estado": "OK",
        "valor": "cuenta 01",
        "mensaje": "Guardaste Cliente 01"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar ID",
        "mensaje": "No encuentro el documento"
      }
