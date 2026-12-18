# POST /api/patients

Create a new patient record.

---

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
curl -X POST "https://api.example.com/v1/api/patients" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Roe",
    "age": 38,
    "gender": "Female",
    "diagnosis": "Asthma"
  }'
```

## Success response (201 Created)

```
{
  "id": 102,
  "name": "Jane Roe",
  "age": 38,
  "gender": "Female",
  "diagnosis": "Asthma"
}
```

---

## Error responses

### 400 Bad Request
```
{ "error": "Field 'name' is required" }
```

### 401 Unauthorized
```
{ "error": "Missing or invalid token" }
```
