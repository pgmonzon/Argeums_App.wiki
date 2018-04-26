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

> **"iat"**: fecha y hora actual

> **"pas"**: encriptar to base64 crypto usando AES, para desarrollo es "dev"

> **"usr"**: usuario que se loguea, para desarrollo es "dev"

### Verify Signature

    HMACSHA256(
      base64UrlEncode(header) + "." +
      base64UrlEncode(payload),
      1210
    ) secret base64 encoded

> **Firma:** para desarrollo 1210