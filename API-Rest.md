API REST para integração com outros sistemas:

Endpoint:
`GET https://marreta.pcdomanual.com/api/https://exemplo.com`
Resposta de sucesso:
```
{
    "status": 200,
    "url": "https://marreta.pcdomanual.com/p/https://exemplo.com"
}
```
Resposta de erro:
```
{
    "status": 400,
    "error": {
        "code": "INVALID_URL",
        "message": "Formato de URL inválido"
    }
}
```