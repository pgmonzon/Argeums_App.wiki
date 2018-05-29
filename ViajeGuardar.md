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
        "fechaHora": "2018-05-21T11:30:00.000Z",
        "vuelta": "1ra",
        "cliente_id": "5af61abecf1e8c42087dd03b",
        "cliente": "Frávega..",
        "tipoUnidad_id": "5afc28c1cf1e8c42087ddb5b",
        "tipoUnidad": "sider tipo 3",
        "transportista_id": "5afc32e1cf1e8c42087ddc26",
        "transportista": "Transportes Cacho",
        "unidad_id": "5aeb717ebbffc5253c4e67fa",
        "unidad": "KPN 19801",
        "personal_id": "5aeb7d60bbffc504a43a9cea",
        "personal": "Juan Perez01",
        "celular": "4444 5555",
        "tipo": "chofer",
        "peajes": 1,
        "adicional": "y descarga",
        "importe": 125,
        "observaciones": "sdfsdfsdfsdfs01",
        "kilometraje": 1,
        "regreso": 3,
        "remitosDetalle": "154678-78987-789987",
        "paradas": [
          {
            "locacion_id": "5af1b5a7bbffc520fc7e31ca",
            "locacion": "Depósito01"
          },
          {
            "locacion_id": "5af0999fbbffc504289f785a",
            "locacion": "Intermedia01"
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
