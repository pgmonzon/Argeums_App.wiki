Trae las facturas en un rango de fechas.
## Llamada
### URI: "http://68.66.207.67:3113/facturasTraerFechas"

### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:**

      {
        "fechaDesde": "2018-05-01T00:00:00.000Z",
        "fechaHasta": "2018-05-30T23:59:59.000Z"
      }

## Respuestas
### Respuesta OK:
* **Status:** 200 OK
* **JSON:**

      [
        {
          "id": "5b103e52bbffc501e0725458",
          "letra": "A",
          "suc": "0006",
          "numero": "00000013",
          "fecha": "2018-05-21T08:30:00-03:00",
          "vencimiento": "2018-05-21T08:30:00-03:00",
          "cliente_id": "5af61abecf1e8c42087dd03b",
          "cliente": "Frávega..",
          "cuit": "20-15818768-6",
          "descripcion": "por servicios prestados",
          "neto": 1000,
          "noGravado": 100,
          "iva105": 0,
          "iva21": 210,
          "total": 1210,
          "cuentaIngresa": "",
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
          "fechaFacturacion": "2018-05-31T15:26:26.396-03:00",
          "usuarioFacturacion_id": "5adf777cbbffc53e2cb9a6d2",
          "usuarioFacturacion": "patricio",
          "timestamp": "2018-05-31T15:26:26.396-03:00"
        },
        {
          "id": "5b103e52bbffc501e0725458",
          "letra": "A",
          "suc": "0006",
          "numero": "00000013",
          "fecha": "2018-05-21T08:30:00-03:00",
          "vencimiento": "2018-05-21T08:30:00-03:00",
          "cliente_id": "5af61abecf1e8c42087dd03b",
          "cliente": "Frávega..",
          "cuit": "20-15818768-6",
          "descripcion": "por servicios prestados",
          "neto": 1000,
          "noGravado": 100,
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
          "fechaFacturacion": "2018-05-31T15:26:26.396-03:00",
          "usuarioFacturacion_id": "5adf777cbbffc53e2cb9a6d2",
          "usuarioFacturacion": "patricio",
          "timestamp": "2018-05-31T15:26:26.396-03:00"
        }
      ]

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "INVALID_PARAMS: No puedo ordenar"
      }
