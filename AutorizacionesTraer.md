Trae las autorizaciones que cumplen con el filtro del body.
## Llamada
### URI: "http://68.66.207.67:3113/autorizaciones"

### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:**

      {
        "estado": "Pendiente"
      }

  > Los valores posibles son: **Pendiente - Autorizado - Rechazado**

## Respuestas
### Respuesta OK:
* **Status:** 200 OK
* **JSON:**

      [
        {
          "id": "5b0ef70dbbffc510ac491809",
          "empresa_id": "",
          "viaje_id": "5b0ef6b4bbffc510ac491806",
          "fechaHora": "2018-05-21T08:30:00-03:00",
          "recorrido": "Depósito01 -> Intermedia01",
          "kilometraje": 1,
          "solicitante_id": "5adf777cbbffc53e2cb9a6d2",
          "solicitante": "patricio",
          "solicitanteFecha": "2018-05-30T16:10:05.949-03:00",
          "tipoSolicitud": "Tarifario Cliente",
          "titular_id": "5af61abecf1e8c42087dd03b",
          "titular": "Frávega..",
          "importeTarifario": 0,
          "importeSugerido": 456,
          "autorizante_id": "5adf777cbbffc53e2cb9a6d2",
          "autorizante": "patricio",
          "autorizanteFecha": "2018-05-30T16:39:26.517-03:00",
          "importeAutorizado": 0,
          "estado": "Autorizado",
          "timestamp": "2018-05-30T16:39:26.517-03:00"
        }
      ]

### Respuesta ERROR:
* **Status:** 203 Non-Authoritative Information / 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "No encontré documento"
      }
