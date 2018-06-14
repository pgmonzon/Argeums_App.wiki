Crea nuevas facturas.
## Llamada
### URI: "http://68.66.207.67:3113/factura"
### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:** 

      {
        "letra": "A",
        "suc": "0006",
        "numero": "00000013",
        "fecha": "2018-05-21T11:30:00.000Z",
        "vencimiento": "2018-05-21T11:30:00.000Z",
        "cliente_id": "5af61abecf1e8c42087dd03b",
        "cliente": "Frávega..",
        "cuit": "20-15818768-6",
        "descripcion": "por servicios prestados",
        "neto": 1000,
        "noGravado": 100,
        "iva105": 0,
        "iva21": 210,
        "total": 1210,
        "cuentaIngreso": "4001001",
        "viajesFact": [
          {
            "viaje_id": "5b103c23bbffc5250c5f43d8",
            "fechaHora": "2018-05-21T11:30:00.000Z",
            "recorrido": "depóstio 1 -> cliente 1",
            "valor": 400
          },
          {
            "viaje_id": "5b103c16bbffc5250c5f43d5",
            "fechaHora": "2018-05-21T11:30:00.000Z",
            "recorrido": "depóstio 1 -> cliente 2",
            "valor": 600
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
        "mensaje": "Agregaste una factura para Cliente"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "INVALID_PARAMS: ya existe"
      }
