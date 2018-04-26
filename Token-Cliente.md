Devuelve el token del cliente para el método autorizar.
## Llamada
### URI: "http://68.66.207.67:3113/tokenCliente"
### Método: POST
### Headers:
* **Vacío** 
### Body:
* **JSON:**

      {
        "usuario": "dev",
        "clave": "dev",
        "audience": "app_desarrollo"
      }

## Respuestas
### Respuesta OK:
* **Status:** 200 OK
* **JSON:**

      {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1MjQ3NzYwOTEsInBhcyI6IkR1dmJocFh5TGpzM0dwSExobHRxZm9pZGdBPT0iLCJ1c3IiOiJkZXYifQ.4kAGAXfJi9fpSFcC2Fh_LCcBkec-hmor6pe82PWH3R0",
      }

### Respuesta ERROR:
* **Status:** 400 Bad Request / 500 Internal Server Error
* **JSON:**

      {
        "estado": "ERROR",
        "valor": "Campos obligatorios en vacío",
        "mensaje": "INVALID_PARAMS: Usuario, clave y audience no pueden estar vacíos"
      }
