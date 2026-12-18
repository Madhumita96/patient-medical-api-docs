# Patient Medical Data API Documentation

Sample API reference documentation for a fictional Patient Medical Data REST API. This repository is a technical writing sample: the API, the base URL (`api.example.com`) and all patient records are invented, and no real patient data is used.

## What is covered

| Section | File | Description |
|---------|------|-------------|
| Overview | [docs/01-overview.md](docs/01-overview.md) | What the API does, base URL, formats and a quick start |
| Authentication | [docs/02-authentication.md](docs/02-authentication.md) | Bearer token authentication and auth-related errors |
| Endpoints | [docs/03-endpoints.md](docs/03-endpoints.md) | Summary of all endpoints and status codes |
| Endpoint reference | [endpoints/](endpoints/) | One page per endpoint: parameters, request, response and errors |

## Endpoint reference

- [GET /api/patients](endpoints/get-patients.md): list patients with pagination
- [GET /api/patients/{id}](endpoints/get-patient-by-id.md): get one patient
- [POST /api/patients](endpoints/post-patient.md): create a patient
- [PUT /api/patients/{id}](endpoints/put-patient.md): update a patient
- [DELETE /api/patients/{id}](endpoints/delete-patient.md): delete a patient

## Writing approach

- Task-based pages with a consistent structure: description, parameters, example request, success response, error responses
- Copy-and-paste `curl` examples
- Plain language, following Microsoft Style Guide conventions

## License

Licensed under the terms in [LICENSE](LICENSE).
