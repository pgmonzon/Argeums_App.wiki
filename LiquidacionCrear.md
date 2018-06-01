Crea nuevas liquidaciones.
## Llamada
### URI: "http://68.66.207.67:3113/liquidacion"
### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:** 

      {
        "liquidacion": "1",
        "fecha": "2018-05-21T11:30:00.000Z",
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
            "fechaHora": "2018-05-21T11:30:00.000Z",
            "recorrido": "depóstio 1 -> cliente 1",
            "valor": 150
          },
          {
            "viaje_id": "5b103c16bbffc5250c5f43d5",
            "fechaHora": "2018-05-21T11:30:00.000Z",
            "recorrido": "depóstio 1 -> cliente 2",
            "valor": 230
          }
        ]
      }

## Respuestas
### Respuesta OK:
* **Status:** 201 CREATED
* **JSON:**

      {
        "estado": "OK",
        "valor": "cleinte",
        "mensaje": "Agregaste una liquidación para Transporte Cacho"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "INVALID_PARAMS: ya existe"
      }
