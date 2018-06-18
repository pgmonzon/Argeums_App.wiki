Trae las rendiones de un personal.
## Llamada
### URI: "http://68.66.207.67:3113/rendicionPersonal/{docID}"
> {docID} es el "_id" del personal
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
          "id": "5b281322bbffc52c40b50fde",
          "personal_id": "5b057f56bbffc5262c4ee858",
          "personal": "Pedro gonzalez",
          "fechaHora": "2018-06-18T17:16:34.252-03:00",
          "cuentaGasto_id": "5aeb5fe2bbffc523dc7c1f4f",
          "cuentaGasto": "cuenta 02",
          "observaciones": "osdfsdfsdsd",
          "ingreso": 0,
          "egreso": 70,
          "saldo": 1630,
          "timestamp": "2018-06-18T17:16:34.252-03:00"
        },
        {
          "id": "5b281306bbffc52c40b50fdb",
          "personal_id": "5b057f56bbffc5262c4ee858",
          "personal": "Pedro gonzalez",
          "fechaHora": "2018-06-18T17:16:06.73-03:00",
          "cuentaGasto_id": "5aeb5fe2bbffc523dc7c1f4f",
          "cuentaGasto": "cuenta 02",
          "observaciones": "osdfsdfsdsd",
          "ingreso": 180,
          "egreso": 0,
          "saldo": 1700,
          "timestamp": "2018-06-18T17:16:06.73-03:00"
        },
        {
          "id": "5b2812debbffc52c40b50fd8",
          "personal_id": "5b057f56bbffc5262c4ee858",
          "personal": "Pedro gonzalez",
          "fechaHora": "2018-06-18T17:15:26.563-03:00",
          "cuentaGasto_id": "5aeb5fe2bbffc523dc7c1f4f",
          "cuentaGasto": "cuenta 02",
          "observaciones": "osdfsdfsdsd",
          "ingreso": 1520,
          "egreso": 0,
          "saldo": 1520,
          "timestamp": "2018-06-18T17:15:26.563-03:00"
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
