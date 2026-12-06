# NSPIRE Field Inspections

A mobile-friendly, offline-first inspection log for recording NSPIRE findings.

## Features

- Records property, unit, inspection date, inspector, findings, and notes
- Severity choices: None, Low, Moderate, Severe, or Life-Threatening
- Stores records locally with IndexedDB
- Automatically syncs pending records to a configured JSON POST endpoint
- Exports all saved records as JSON
- Works as an installable PWA-style offline page

## Use

1. Open the app over HTTPS or from `localhost`.
2. Enter a sync endpoint and inspector name.
3. Add an inspection and save it.
4. Use **Sync now** or wait for automatic syncing when the endpoint is available.

If no endpoint is configured, records remain available locally and can be exported as JSON.
