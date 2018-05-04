Trae los básicos de sindicato que cumplen con el filtro del body.
## Llamada
### URI: "http://68.66.207.67:3113/basicoSindicatos/{orden}/{limite}"
> {orden} es el campo por el cual devuelve ordenado. Precedido del signo "-" lo devuelve en orden decreciente. Por ejemplo: "tipo_unidad" devuelve en orden creciente, "-tipo_unidad" devuelve en orden decreciente

> {limite} es la cantidad de documentos que devuelve, para traer todos poner "9999"

### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token devuelto por el método [/autorizar](https://github.com/pgmonzon/Argeums_App/wiki/Autorizar)

### Body:
* **JSON:**

      {
        "basico_sindicato": ""
      }

  > Con el campo vacío devuelve todos los documentos, sino filtra por el valor

## Respuestas
### Respuesta OK:
* **Status:** 200 OK
* **JSON:**

      [
        {
          "id": "5ae62fcbbbffc538c445f749",
          "basico_sindicato": "sindicato 01",
          "activo": true,
          "borrado": false,
          "timestamp": "2018-04-29T17:49:15.985-03:00"
        },
        {
          "id": "5ae62fbfbbffc538c445f746",
          "basico_sindicato": "sindicato 02",
          "activo": true,
          "borrado": false,
          "timestamp": "2018-04-29T17:49:03.463-03:00"
        },
        {
          "id": "5ae6259fbbffc538c445f720",
          "basico_sindicato": "sindicato 03",
          "activo": false,
          "borrado": false,
          "timestamp": "2018-04-29T17:59:34.782-03:00"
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
