Crea nuevos artículos.
## Llamada
### URI: "http://68.66.207.67:3113/sbrArticulo"
### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:** 

      {
        "rubro_id": "5b97c799cb74e431989c1c86",
        "rubro": "Fundas Brillantes",
        "articulo": "funda re brillante con diamantes IIIi35544",
        "codigoBarras": "1234567890123784",
        "precio": 100.45,
         "esPromo": true,
        "promos": [
          {
            "articulo_id": "5b217059bbffc50f782f1fad",
            "articulo": "funda",
            "cantidad": 2
          },
          {
            "articulo_id": "5b217059bbffc50f782f1fad",
            "articulo": "protector",
            "cantidad": 1
          }
        ],
        "activo": true
      }

## Respuestas
### Respuesta OK:
* **Status:** 201 CREATED
* **JSON:**

      {
        "estado": "OK",
        "valor": "funda re brillante con diamantes IIIi35544",
        "mensaje": "funda re brillante con diamantes IIIi35544"
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "INVALID_PARAMS: funda re brillante con diamantes IIIi35544 ya existe"
      }
