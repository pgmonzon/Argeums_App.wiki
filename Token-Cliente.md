Devuelve el token del cliente para el método autorizar.
## Llamada
### URI: "http://68.66.207.67:3113/tokenCliente"
### Método: POST
### Headers:
* **Vacío** 
### Body:
* **JSON:**
      {
        "usuario": "patricio",
	"clave": "laser",
	"audience": "yangee_desarrollo"
      }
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
