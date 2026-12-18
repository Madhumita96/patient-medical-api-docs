# Authentication

The Patient Medical Data API uses **API key-based bearer token authentication**.

Every request must include the following header:

```
Authorization: Bearer YOUR_API_KEY
```

## How it works

1. You obtain an API key from the system administrator.
2. You include the API key in the `Authorization` header of every request.
3. If the key is valid, the API processes your request.
4. If the key is missing or invalid, the API returns a `401 Unauthorized` error.

## Example cURL request

```bash
curl -X GET "https://api.example.com/v1/api/patients" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Authentication errors

| Status code | Meaning | Description |
|-------------|---------|-------------|
| **401 Unauthorized** | Invalid API key | The token is missing or incorrect |
| **403 Forbidden** | Not allowed | The API key does not have permission for this action |
| **429 Too Many Requests** | Rate limit exceeded | Too many requests in a short time |

## Keep your API key secure

- Never put your API key in client-side code or a public repository.
- Store it in an environment variable or a secrets manager.
- Request a new key from your administrator if you think it was exposed.
