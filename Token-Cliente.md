Formato del token que debe generar el cliente API para autorizar

### Header

    {
      "alg": "HS256",
      "typ": "JWT"
    }

### Payload

    {
      "iat": 1524066941,
      "pas": "41_zpxvF69sOA_yz5uc306aYOw==",
      "usr": "dev"
    }

> "iat": fecha y hora actual
> "pas": 
> "usr": usuario que se loguea para desarrollo es "dev"