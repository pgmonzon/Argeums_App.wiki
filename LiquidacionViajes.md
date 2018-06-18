Trae los viajes de una liquidación.
## Llamada
### URI: "http://68.66.207.67:3113/factura/{docID}"
> {docID} es el "_id" de la liquidación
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

      [
        {
          "id": "5b103ea3bbffc501e072545b",
          "letra": "A",
          "suc": "0006",
          "numero": "00000013",
          "fecha": "2018-05-19T08:30:00-03:00",
          "vencimiento": "2018-05-19T08:30:00-03:00",
          "cliente_id": "5af61abecf1e8c42087dd03b",
          "cliente": "Frávega..",
          "descripcion": "por servicios prestados",
          "neto": 1000,
          "iva105": 0,
          "iva21": 210,
          "total": 1210,
          "cuentaIngreso": "",
          "viajesFact": [
            {
              "viaje_id": "5b103c23bbffc5250c5f43d8",
              "fechaHora": "2018-05-21T08:30:00-03:00",
              "recorrido": "depóstio 1 -> cliente 1",
              "valor": 400
            },
            {
              "viaje_id": "5b103c16bbffc5250c5f43d5",
              "fechaHora": "2018-05-21T08:30:00-03:00",
              "recorrido": "depóstio 1 -> cliente 2",
              "valor": 600
            }
          ],
          "fechaFacturacion": "2018-05-31T15:27:47.409-03:00",
          "usuarioFacturacion_id": "5adf777cbbffc53e2cb9a6d2",
          "usuarioFacturacion": "patricio",
          "timestamp": "2018-05-31T15:27:47.409-03:00"
        }
      ]

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar ID",
        "mensaje": "INVALID_PARAMS: No encuentro el documento"
      }
