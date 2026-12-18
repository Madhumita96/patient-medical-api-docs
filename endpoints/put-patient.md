# PUT /api/patients/{id}

Update an existing patient record. The request replaces the stored values with the values you send.

---

## Path parameter

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Unique patient ID |

## Request body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Full name of the patient |
| age | integer | Yes | Age in years |
| gender | string | Yes | Gender of the patient |
| diagnosis | string | No | Primary diagnosis |

---

## Example request

```bash
curl -X PUT "https://api.example.com/v1/api/patients/102" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Roe",
    "age": 39,
    "gender": "Female",
    "diagnosis": "Asthma"
  }'
```

## Success response (200 OK)

```
{
  "id": 102,
  "name": "Jane Roe",
  "age": 39,
  "gender": "Female",
  "diagnosis": "Asthma"
}
```

---

## Error responses

### 400 Bad Request
```
{ "error": "Field 'age' must be an integer" }
```

### 401 Unauthorized
```
{ "error": "Missing or invalid token" }
```

### 404 Not Found
```
{ "error": "Patient not found" }
```
