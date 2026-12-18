# Overview

The Patient Medical Data API is a REST API for managing basic patient records. Use it to list, retrieve, create, update and delete patient information from your healthcare application.

> **Note:** This is sample documentation. The base URL and all data in the examples are fictional.

## Base URL

```
https://api.example.com/v1
```

All endpoint paths in this documentation are relative to the base URL.

## Request and response format

- Requests that send data use JSON. Set the `Content-Type: application/json` header.
- All responses are returned as JSON.

## Authentication

Every request must include an API key as a bearer token. See [Authentication](02-authentication.md) for details.

## Quick start

Send your first request to list patients:

```bash
curl -X GET "https://api.example.com/v1/api/patients?page=1&limit=10" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

A successful request returns `200 OK` and a JSON list of patients.

## Next steps

- Review the [endpoint summary](03-endpoints.md).
- Open an endpoint page in the [endpoints](../endpoints/) folder for parameters, examples and errors.
