Devuelve el token con el cual operar y el menú habilitado para el usuario.
## Llamada
### URI: "http://68.66.207.67:3113/autorizar"
### Método: POST
### Headers:
* **Authorization:** eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQwNTk3NTYsInBhcyI6IkxJTHJUZnR3TC11ZkJITk4tbUlKZWpfUW1RPT0iLCJ1c3IiOiJkZXYifQ.H63e3TxsL5FCZsb0Rpayjjy4ueW2Gzwhw1L5iufk9Bw 

    > Token generado de acuerdo a lo especificado en [Formato Token](https://github.com/pgmonzon/Argeums_App/wiki/FormatoToken)

    > Puede generar el token con el método [TokenCliente](https://github.com/pgmonzon/Argeums_App/wiki/TokenCliente)

### Body:
* **JSON:** 

      {
        "api_clienteID": "app_desarrollo"
      }

    > Para el ambiente de desarrollo utilizar "app_desarrollo"


## Respuestas
### Respuesta OK:
* **Status:** 200 OK
* **JSON:**

      {
        "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJjaWQiOiI1YWQ3NGRmNDc4ZGNlZjBiODQ5MGUzMDMiLCJjbHQiOiJhcHBfZGVzYXJyb2xsbyIsImVpZCI6IjVhZDc0OTM2NzhkY2VmMGI4NDkwZTMwMSIsImV4cCI6MTUzMDA2MDA4MywiaWF0IjoxNTI0MDYwMDgzLCJyYmMiOiJ6dzhhMW9IVmRLTklDMlMybENaUmQzakFNZz09IiwidWlkIjoiNWFkNzQ4YjJjZjFlOGMwMzEyOTIwZThhIiwidXNyIjoiZGV2In0.OssL_rcVl0-IiG6TdbEeIBUcUspNxs7pVhoNfvND5ZqAZjGLDqgANnlxo3yWHhq9AA6RbjmoK6D-aksZMPKEf9vKki-C3Oi4yi_etni59q5f5gqvfy1L0-k7Wqi9aRMxrisvlsLjAR4qzBra7JnKcNGR0Owow8sVvePLgXJXllA",
        "logo": "orbit.jpg",
        "usuario": "Desarrollo Aplicación",
        "menu": [
          {
              "opcion": "Seguridad",
              "sub": [
                  {
                      "opcion": "Usuarios"
                  },
                  {
                      "opcion": "Roles"
                  }
              ]
          },
          {
              "opcion": "Proveedores",
              "sub": [
                  {
                      "opcion": "Tipo Unidades"
                  },
                  {
                      "opcion": "Unidades"
                  },
                  {
                      "opcion": "Choferes"
                  }
              ]
          }
        ]
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "ValidarTokenCliente",
        "mensaje": "INVALID_PARAMS: El clienteAPI no existe"
      }
