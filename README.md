# patient-management

The workspace for a patient management system built as Spring Boot microservices. It holds the IntelliJ project,
the services as submodules, and ready-made HTTP requests for trying them.

| Path | What it is |
|------|------------|
| `patient-service` | [AbiXnash/patient-service](https://github.com/AbiXnash/patient-service): the patient records REST API (port 4000) |
| `api-requests/patient-service/` | IntelliJ / VS Code REST Client requests: `get-patients.http`, `create-patient.http`, `update-patient.http`, `delete-patient.http` |
| `.idea/`, `patient-management.iml` | IntelliJ IDEA project files |

## Set up

`patient-service` is recorded as a submodule, but the repository has no `.gitmodules` file, so
`git submodule update` can't fetch it. Clone it into place yourself:

```bash
git clone https://github.com/AbiXnash/patient-management.git
cd patient-management
rm -rf patient-service && git clone https://github.com/AbiXnash/patient-service.git
```

Then start the service (see its README) and run the requests in `api-requests/` from your editor.
