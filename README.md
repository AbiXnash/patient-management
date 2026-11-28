# patient-management

The workspace for a patient management system built as Spring Boot microservices. It holds the IntelliJ project,
the services as submodules, and ready-made HTTP requests for trying them.

| Path | What it is |
|------|------------|
| `patient-service` | [AbiXnash/patient-service](https://github.com/AbiXnash/patient-service): the patient records REST API (port 4000) |
| `api-requests/patient-service/` | IntelliJ / VS Code REST Client requests: `get-patients.http`, `create-patient.http`, `update-patient.http`, `delete-patient.http` |
| `.idea/`, `patient-management.iml` | IntelliJ IDEA project files |

## Set up

```bash
git clone --recurse-submodules https://github.com/AbiXnash/patient-management.git
```

Already cloned? Run `git submodule update --init`.

Then start the service (see its README) and run the requests in `api-requests/` from your editor.
