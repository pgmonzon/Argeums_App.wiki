Trae los viajes pendientes de liquidar de un transportista.
## Llamada
### URI: "http://68.66.207.67:3113/viajesFacturar/{docID}"
> {docID} es el "_id" del transportista

### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:

    vacío

## Respuestas
### Respuesta OK:
* **Status:** 200 Ok
* **JSON:**

      [
        {
          "id": "5b103c23bbffc5250c5f43d8",
          "fechaHora": "2018-05-30T08:30:00-03:00",
          "vuelta": "2ra",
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
          "paradas": [
            {
              "locacion_id": "5af1b5a7bbffc520fc7e31ca",
              "locacion": "Depósito01"
            },
            {
              "locacion_id": "5af0999fbbffc504289f785a",
              "locacion": "Intermedia01"
            }
          ],
          "recorrido": "Depósito01 -> Intermedia01",
          "kilometraje": 1,
          "regreso": 3,
          "tarifarioCliente": "",
          "tarifaValor": 0,
          "valorViaje": 0,
          "autValorViaje_id": "111111111111111111111111",
          "autValor": "",
          "autValorViajeFecha": "0001-01-01T00:00:00Z",
          "tarifarioTransportista": "",
          "tarifaCosto": 0,
          "costoViaje": 0,
          "autCostoViaje_id": "111111111111111111111111",
          "autCosto": "",
          "autCostoViajeFecha": "0001-01-01T00:00:00Z",
          "peajes": 1,
          "adicional": "y descarga",
          "importe": 125,
          "observaciones": "sdfsdfsdfsdfs01",
          "estado": "Ok",
          "cancelado_id": "111111111111111111111111",
          "canceladoUsuario": "",
          "canceladoFecha": "0001-01-01T00:00:00Z",
          "canceladoObser": "",
          "remitos": true,
          "remitosDetalle": "",
          "remitos_id": "111111111111111111111111",
          "remitosUsuario": "",
          "remitosFecha": "0001-01-01T00:00:00Z",
          "factura_id": "5b103ea4bbffc501e072545e",
          "factura": "A 0006-00000013",
          "fechaFacturacion": "2018-05-31T15:27:48.114-03:00",
          "usuarioFacturacion_id": "5adf777cbbffc53e2cb9a6d2",
          "usuarioFacturacion": "patricio",
          "liquidacion_id": "111111111111111111111111",
          "liquidacion": "",
          "fechaLiquidacion": "0001-01-01T00:00:00Z",
          "usuarioLiquidacion_id": "111111111111111111111111",
          "usuarioLiquidacion": "",
          "editable": true,
          "timestamp": "2018-05-31T15:27:48.116-03:00"
        }
      ]

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "5afdc6e3bbffc517440766198",
        "mensaje": "INVALID_PARAMS: Formato ID incorrecto"
      }
