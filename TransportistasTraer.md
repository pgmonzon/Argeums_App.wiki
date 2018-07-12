Trae los transportistas que cumplen con el filtro del body.
## Llamada
### URI: "http://68.66.207.67:3113/transportistas/{orden}/{limite}"
> {orden} es el campo por el cual devuelve ordenado. Precedido del signo "-" lo devuelve en orden decreciente. Por ejemplo: "tipo_unidad" devuelve en orden creciente, "-tipo_unidad" devuelve en orden decreciente

> {limite} es la cantidad de documentos que devuelve, para traer todos poner "9999"

### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:**

      {
        "transportista": ""
      }

  > Con el campo vacío devuelve todos los documentos, sino filtra por el valor

## Respuestas
### Respuesta OK:
* **Status:** 200 OK
* **JSON:**

      [
        {
          "id": "5af1e0f4bbffc50e745bddba",
          "transportista": "Transportista01",
          "mail": "transp@gmail.com",
          "factura": "A",
          "contactos": [
            {
              "nombre": "Alberto Perez",
              "cargo": "Gte.Logística",
              "telefono": "+54 11 4569-7894"
            },
            {
              "nombre": "José Gonzalez",
              "cargo": "Gte.Pago Proveedores",
              "telefono": "+54 11 4569-7894"
            }
          ],
          "tarifarios": [
            {
              "tarifario": "Tarifas por recorrido",
              "tipo": "recorrido",
              "cliente_id" : "5b215882bbffc52fe0db5f5c",
              "tipoUnidad_id": "111111111111111111111111",
              "vuelta": "2da",
              "tipoServicio": "chofer",
              "recorrido": [
                  {
                    "locacion_id": "5af1b5a7bbffc520fc7e31c4"
                  },
                  {
                    "locacion_id": "5af0999fbbffc504289f7859"
                  }
              ],
              "importe": 2870.46,
              "vigenteDesde": "2018-01-01T17:03:21.567-03:00",
              "vigenteHasta": "2038-01-01T17:03:21.567-03:00",
              "activo": true
            },
            {
              "tarifario": "Tarifas por kilometraje",
              "tipo": "kilometraje",
              "cliente_id" : "5b215882bbffc52fe0db5f5c",
              "tipoUnidad_id": "111111111111111111111111",
              "vuelta": "2da",
              "tipoServicio": "chofer",
              "importe": 74.87,
              "vigenteDesde": "2018-01-01T17:03:21.567-03:00",
              "vigenteHasta": "2038-01-01T17:03:21.567-03:00",
              "activo": true
            },
            {
              "tarifario": "Tarifas por kilometraje por tipo de unidad",
              "tipo": "kilometraje",
              "cliente_id" : "5b215882bbffc52fe0db5f5c",
              "tipoUnidad_id": "5ae9fe86bbffc50f500237dc",
              "importe": 74.87,
              "vigenteDesde": "2018-01-01T17:03:21.567-03:00",
              "vigenteHasta": "2038-01-01T17:03:21.567-03:00",
              "activo": true
            },
            {
              "tarifario": "Tarifas por rango kilometraje",
              "tipo": "rango kilometraje",
              "cliente_id" : "5b215882bbffc52fe0db5f5c",
              "tipoUnidad_id": "111111111111111111111111",
              "vuelta": "2da",
              "tipoServicio": "chofer",
              "kmHasta": 1000,
              "importe": 957,
              "vigenteDesde": "2018-01-01T17:03:21.567-03:00",
              "vigenteHasta": "2038-01-01T17:03:21.567-03:00",
              "activo": true
            }
          ],
          "activo": true,
          "borrado": false,
          "timestamp": "2018-05-08T15:06:44.969-03:00"
        }
      ]

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Buscar",
        "mensaje": "INVALID_PARAMS: No puedo ordenar por -tipo"
      }
