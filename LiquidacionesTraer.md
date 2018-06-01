Trae las liquidaciones.
## Llamada
### URI: "http://68.66.207.67:3113/liquidaciones"

### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:**

    vacío

## Respuestas
### Respuesta OK:
* **Status:** 200 OK
* **JSON:**

      [
        {
          "id": "5b103e52bbffc501e0725458",
          "liquidacion": "1",
          "fecha": "2018-05-21T08:30:00-03:00",
          "transportista_id": "5af61abecf1e8c42087dd03b",
          "transportista": "Transporte Cacho",
          "descripcion": "por servicios prestados",
          "neto": 200,
          "iva105": 0,
          "iva21": 42,
          "total": 242,
          "cuentaIngreso": "2001001",
          "viajesLiq": [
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
          "fechaLiquidacion": "2018-05-31T15:26:26.396-03:00",
          "usuarioLiquidacion_id": "5adf777cbbffc53e2cb9a6d2",
          "usuarioLiquidacion": "patricio",
          "timestamp": "2018-05-31T15:26:26.396-03:00"
        },
        {
          "id": "5b103e52bbffc501e0725458",
          "liquidacion": "2",
          "fecha": "2018-05-21T08:30:00-03:00",
          "transportista_id": "5af61abecf1e8c42087dd03b",
          "transportista": "Transporte Cacho",
          "descripcion": "por servicios prestados",
          "neto": 200,
          "iva105": 0,
          "iva21": 42,
          "total": 242,
          "cuentaIngreso": "2001001",
          "viajesLiq": [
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
          "fechaLiquidacion": "2018-05-31T15:26:26.396-03:00",
          "usuarioLiquidacion_id": "5adf777cbbffc53e2cb9a6d2",
          "usuarioLiquidacion": "patricio",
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
