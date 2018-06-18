Trae los viajes que cumplen con el filtro.
## Llamada
### URI: "http://68.66.207.67:3113/viajes"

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
          "id": "5afdc6e3bbffc51744076619",
           "fechaHora": "2018-05-16T03:30:00-03:00",
          "cliente_id": "5af1e0f4bbffc50e745bddba",
          "cliente": "clie 01",
          "tipoUnidad_id": "5ae9fe86bbffc50f500237de",
          "tipoUnidad": "semi",
          "transportista_id": "5af1fb67bbffc539f09c9b7d",
          "transportista": "Alramaxxxxxxxx",
          "unidad_id": "5aeb717ebbffc5253c4e67fd",
          "unidad": "KPN 198",
          "personal_id": "5aeb7d60bbffc504a43a9ce5",
          "personal": "Juan Perez",
          "paradas": [
            {
              "locacion_id": "5af1b5a7bbffc520fc7e31c4",
              "locacion": "Depósito"
            },
            {
              "locacion_id": "5af0999fbbffc504289f7859",
              "locacion": "Intermedia"
            }
          ],
          "recorrido": "Depósito -> Intermedia",
          "kilometraje": 90,
          "tarifarioCliente": "Tarifas por recorrido",
          "tarifaValor": 2870.46,
          "valorViaje": 2870.46,
          "autValorViaje_id": "111111111111111111111111",
          "autValorViajeFecha": "0001-01-01T00:00:00Z",
          "tarifarioTransportista": "Tarifas por recorrido",
          "TarifaCosto": 1140.29,
          "costoViaje": 1140.29,
          "autCostoViaje_id": "111111111111111111111111",
          "autCostoViajeFecha": "0001-01-01T00:00:00Z",
          "peajes": 235.48,
          "observaciones": "sdfsdfsdfsdfs",
          "estado": "Cancelado",
          "cancelado_id": "5adf777cbbffc53e2cb9a6d2",
          "canceladousuario": "patricio",
          "canceladofecha": "2018-05-17T15:17:02.939-03:00",
          "canceladoobser": "per que mi piache",
          "remitos": true,
          "remitos_id": "5adf777cbbffc53e2cb9a6d2",
          "remitosusuario": "patricio",
          "remitosfecha": "2018-05-17T15:39:30.319-03:00",
          "factura_id": "111111111111111111111111",
          "fechafacturacion": "0001-01-01T00:00:00Z",
          "liquidacion_id": "111111111111111111111111",
          "fechaliquidacion": "0001-01-01T00:00:00Z",
          "editable": true,
          "timestamp": "2018-05-17T17:29:57.185-03:00"
        },
        {
          "id": "5afdc6e3bbffc51744076619",
           "fechaHora": "2018-05-16T03:30:00-03:00",
          "cliente_id": "5af1e0f4bbffc50e745bddba",
          "cliente": "clie 01",
          "tipoUnidad_id": "5ae9fe86bbffc50f500237de",
          "tipoUnidad": "semi",
          "transportista_id": "5af1fb67bbffc539f09c9b7d",
          "transportista": "Alramaxxxxxxxx",
          "unidad_id": "5aeb717ebbffc5253c4e67fd",
          "unidad": "KPN 198",
          "personal_id": "5aeb7d60bbffc504a43a9ce5",
          "personal": "Juan Perez",
          "paradas": [
            {
              "locacion_id": "5af1b5a7bbffc520fc7e31c4",
              "locacion": "Depósito"
            },
            {
              "locacion_id": "5af0999fbbffc504289f7859",
              "locacion": "Intermedia"
            }
          ],
          "recorrido": "Depósito -> Intermedia",
          "kilometraje": 90,
          "tarifarioCliente": "Tarifas por recorrido",
          "tarifaValor": 2870.46,
          "valorViaje": 2870.46,
          "autValorViaje_id": "111111111111111111111111",
          "autValorViajeFecha": "0001-01-01T00:00:00Z",
          "tarifarioTransportista": "Tarifas por recorrido",
          "TarifaCosto": 1140.29,
          "costoViaje": 1140.29,
          "autCostoViaje_id": "111111111111111111111111",
          "autCostoViajeFecha": "0001-01-01T00:00:00Z",
          "peajes": 235.48,
          "observaciones": "sdfsdfsdfsdfs",
          "estado": "Cancelado",
          "cancelado_id": "5adf777cbbffc53e2cb9a6d2",
          "canceladousuario": "patricio",
          "canceladofecha": "2018-05-17T15:17:02.939-03:00",
          "canceladoobser": "per que mi piache",
          "remitos": true,
          "remitos_id": "5adf777cbbffc53e2cb9a6d2",
          "remitosusuario": "patricio",
          "remitosfecha": "2018-05-17T15:39:30.319-03:00",
          "factura_id": "111111111111111111111111",
          "fechafacturacion": "0001-01-01T00:00:00Z",
          "liquidacion_id": "111111111111111111111111",
          "fechaliquidacion": "0001-01-01T00:00:00Z",
          "editable": true,
          "timestamp": "2018-05-17T17:29:57.185-03:00"
        }
      ]

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "No encuentro documentos"
      }
