# DELETE /api/patients/{id}

Delete a patient record. This action cannot be undone.

---

## Path parameter

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Unique patient ID |

---

## Example request

```bash
curl -X DELETE "https://api.example.com/v1/api/patients/102" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Success response (204 No Content)

The API returns an empty response body.

---

## Error responses

### 401 Unauthorized
```
{ "error": "Missing or invalid token" }
```

### 403 Forbidden
```
{ "error": "API key does not have permission to delete records" }
```

### 404 Not Found
```
{ "error": "Patient not found" }
```
