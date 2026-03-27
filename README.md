# Gardin API Code Samples

Official code samples for the [Gardin](https://developers.gardin.ag/docs/gardin-api/gardin-api) API — helping growers and developers access, export, and act on plant health data from Gardin IoT sensors.

---

## Who this is for

- **Growers and agronomists** who want to pull sensor data programmatically without building a full integration.
- **Developers** integrating Gardin data into dashboards, pipelines, or third-party platforms.
- **Data analysts** who want to explore measurement data in Python notebooks.

---

## What's in this repo

| Directory | Purpose |
|---|---|
| [`notebooks/`](notebooks/) | Beginner-friendly Jupyter notebooks for exploring the API interactively |
| [`samples/python/`](samples/python/) | End-to-end runnable Python scripts (COMING SOON) |
| [`samples/typescript/`](samples/typescript/) | End-to-end runnable TypeScript (Node.js) scripts (COMING SOON) |
| [`docs/`](docs/) | Getting started guide and repository standards |

---

## Sample roadmap

The following examples are planned across both notebooks and runnable samples:

- **Authentication** — obtain and refresh API access tokens
- **List Indices** — query indices for a time range
- **List Measurements** — query measurements for a time range
- **Export data** — handle large datasets and write them to CSV
- **Write to database** — persist data locally for offline analysis
- **Filter by control area** — targeted data extraction

---

## Getting started

See [`docs/getting-started.md`](docs/getting-started.md) for prerequisites, environment variable setup, and how to run your first sample.

---

## Authentication

All Gardin API requests require a valid Client Id and Client Secret.

To use them with the end-to-end code samples, store them in a `.env` file (never commit it). A template is provided at [`.env.example`](samples/.env.example).

---

## License

[LICENSE](LICENSE)
