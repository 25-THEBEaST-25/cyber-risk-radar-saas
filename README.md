# Cyber Risk Radar (SaaS scaffold)

A **work-in-progress portfolio/learning project**: a cybersecurity-SaaS scaffold exploring
continuous cyber-risk monitoring, posture assessment, remediation guidance and PDF reporting for
SMEs. It is **not** a deployed or production-hardened service.

The project lives in [`build-a-production-grade-cybersecurity-saas/`](build-a-production-grade-cybersecurity-saas/):

- `apps/api/` — FastAPI backend (risk engine, scanners, reporting). See its README for details.
- `apps/web/` — Next.js frontend.

## Running the API tests

```bash
cd build-a-production-grade-cybersecurity-saas/apps/api
python3.11 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest app/tests
```

Some tests exercise pure logic (risk scoring, recommendations) and run standalone; others assume a
PostgreSQL/Redis stack and are intended for a full local environment.
